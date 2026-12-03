# 0001: RTTR Reflection Refactor

- **Status:** Draft
- **Author:** James Kelly
- **Created:** 2026-12-01
- **Related:** 

## Summary

Sound Bakery was built with RTTR. Through RTTR, the ImGui-powered UI and Boost-backed serialization was created. However, only a small part of RTTR is used, it can throw exceptions, and controlling memory is difficult.

The goal is to refactor RTTR into a core part of Sound Bakery. By moving all code into Sound Bakery, we gain: custom memory allocation, better life-time management, the removal of exceptions, a decrease in third-party dependencies, and a reduction in unused code.

## Goals

- Remove all exceptions from reflection code
- Control all memory allocations through the standard Sound Bakery Memory Management system
- Bind reflection lifetime to the sbk::system object
- Remove the dependency on an external reflection library
- Reduce overall code size
- Continue to support UI and serialization
- Support undo and redo commands
- Remove RTTI in the Sound Bakery library to be compatible with the maximum number of engines and projects

## Non-goals

- Refactor serialization
- Replace RTTR 1-for-1
- Upgrade to C++ 26
- Build a command system (undo/redo)
- Remove RTTI from editor tools (Gluten, etc)

## Background

### Dependency

RTTR is fetched from a fork (`james-e-kelly/rttr`) in [src/sound_bakery/CMakeLists.txt](../../../src/sound_bakery/CMakeLists.txt) and linked `PUBLIC`, so every consumer of Sound Bakery sees it. Gluten links it separately in [src/gluten/CMakeLists.txt](../../../src/gluten/CMakeLists.txt).

### Marking up a class

Reflected classes use two macros from [pch.h](../../../src/sound_bakery/pch.h):

- `REGISTER_REFLECTION(T, Bases...)` in the class body. Expands to `RTTR_ENABLE(Bases...)`, which adds a virtual `get_type()`, a virtual `get_ptr()`, and a `base_class_list` typedef. It also adds a static `T::type()` and friends the registration code so private members can be registered.
- `DEFINE_REFLECTION(T)` in the `.cpp`. Defines `T::type()` inside the Sound Bakery library.

Some classes add `RTTR_REGISTRATION_FRIEND` directly (the containers in [src/sound_bakery/node/container](../../../src/sound_bakery/node/container)), and [effect.h](../../../src/sound_bakery/effect/effect.h) friends `register_reflection_types()` by hand.

### Registration

All types are registered in one function, `sbk::reflection::register_reflection_types()` in [reflection.cpp](../../../src/sound_bakery/core/reflection/reflection.cpp). It registers:

- **Enumerations:** `sc_dsp_type`, `sc_dsp_parameter_type`, `object_category`, `action_type`, `sc_encoding_format`.
- **Classes:** a name, a constructor, properties (member pointers or getter/setter pairs), one method (`node::add_effect`), and per-property metadata.
- **Pointer conversions:** `database_ptr<Derived>` ↔ `database_ptr<Base>` and `child_ptr<Derived>` ↔ `child_ptr<Base>` for each class and its bases, via a recursive template over `base_class_list`.

Constructors for database and runtime objects go through `create_sbk_object<T>`, which allocates with the class's category-aware `operator new` and returns a raw pointer. Value-like types (`action`, `int_property`, `float_property`, `sc_dsp_parameter`...) are constructed as objects.

`sbk::engine::system::init` ([system.cpp](../../../src/sound_bakery/system.cpp)) calls registration once per process, guarded by a file-static `s_registeredReflection`. `unregister_reflection_types()` exists but nothing calls it, so the registry outlives every `system` and its memory is not tracked by Sound Bakery's allocators.

### Extending RTTR for Sound Bakery types

- [eastl_reflection.h](../../../src/sound_bakery/core/reflection/eastl_reflection.h): a `sequential_container_mapper` specialisation so `eastl::vector` is recognised as a sequential container.
- [database_ptr.h](../../../src/sound_bakery/core/database/database_ptr.h): `wrapper_mapper` specialisations for `database_ptr<T>` and `child_ptr<T>`. The wrapped value is the object ID, not the object, which is why the pointer conversions above have to be registered by hand.
- [reflection.h](../../../src/sound_bakery/core/reflection/reflection.h): `sbk::cast`, a checked downcast built on `rttr::type::apply_offset`.

### Metadata

Properties carry `sbk::editor::metadata_key` entries ([editor_defines.h](../../../src/sound_bakery/editor/editor_defines.h)): `payload`, `min_max`, `readonly`, `no_grow`, `no_shrink`, `draw_when_wrapped`, `hidden_when_wrapped`, `min_version`, `custom_unit`, `category`. All are read by the editor except `min_version`, which the serializer uses to skip properties when loading older files.

### Consumers

| Consumer | Files | What it uses |
|---|---|---|
| Property editor | [property_drawer.cpp](../../../apps/editor/utils/property_drawer.cpp) | Iterate properties, get/set values, metadata, enum names, wrappers, sequential and associative views, invoke methods |
| Method editor | [method_drawer.cpp](../../../apps/editor/utils/method_drawer.cpp), [add_effect_button.cpp](../../../apps/editor/elements/add_effect_button.cpp) | Method parameters and names, enum values, `invoke` |
| Project tree | [project_nodes_widget.cpp](../../../apps/editor/widgets/project_nodes_widget.cpp) | Category → type sets and display names (via `type_helper`), `rttr_cast`, object creation by type |
| Serialization | [serializer.h](../../../src/sound_bakery/serialization/serializer.h), [serializer.cpp](../../../src/sound_bakery/serialization/serializer.cpp) | Type by name, iterate properties, get/set values, `convert`, wrappers, sequential and associative views, a per-type `if` chain for primitives |
| Object creation | [object_owner.cpp](../../../src/sound_bakery/core/object/object_owner.cpp) | `type.get_constructor().invoke()`, then `variant.convert<object*>()` into a `shared_ptr` with `object_deleter` |
| Object base | [object.h](../../../src/sound_bakery/core/object/object.h) | Cached `get_object_type()`; a templated loop that copies property values between objects, with a `string` → `string_view` special case |
| Object tracking | [object_tracker.cpp](../../../src/sound_bakery/core/object/object_tracker.cpp) | `rttr::type` as a hash-map key (type → tracked objects) |
| Type queries | [type_helper.cpp](../../../src/sound_bakery/util/type_helper.cpp), [node.h](../../../src/sound_bakery/node/node.h) | Type identity, `is_derived_from`, type ↔ category ↔ display name, `can_add_child_type` |
| Gluten and apps | [app.h](../../../src/gluten/app/app.h), [data_source.h](../../../src/gluten/data/data_source.h), [root_widget.h](../../../src/gluten/widgets/root_widget.h), review and viewer apps | Type identity and name only: subsystem logging, config file names, dock assignment |
| Tests | [test_sound_bakery.cpp](../../../tests/test_sound_bakery.cpp) | Lists of types to create |

Approximate counts of RTTR use across `src/` and `apps/`:

| Feature | Uses |
|---|---|
| `type::get<T>()` / `rttr::type` | ~210 |
| `variant` | 81 |
| `instance` | 35 |
| `string_view` | 35 |
| Wrapper queries (`is_wrapper`, `extract_wrapped_value`, `get_wrapped_type`) | 29 |
| `convert` / `can_convert` | 17 |
| Enumeration (`get_enumeration`, `value_to_name`, `name_to_value`) | ~17 |
| Property get/set, `get_metadata` | ~25 |
| `is_derived_from` | 8 |
| Sequential/associative views | ~12 |
| `method` / `invoke` | ~6 |
| `get_by_name`, `apply_offset`, `rttr_cast`, `constructor` | 1–2 each |

Not used: method overloads, default arguments, constructor parameters, plugin/library loading, and properties or methods registered at global (non-class) scope.

### Exceptions

Exceptions from reflection-driven code are caught at two boundaries and turned into `sbk::result` errors: object creation in [object_owner.cpp](../../../src/sound_bakery/core/object/object_owner.cpp) and project save/load in [serializer.h](../../../src/sound_bakery/serialization/serializer.h). Both `catch (const std::exception&)` and cannot tell an RTTR failure from a Boost or allocation failure.

### RTTI

No target sets RTTI flags, so everything builds with compiler RTTI on. Nothing uses `typeid`, `std::type_index` or `std::any`. There are six `dynamic_cast`s:

- [object_owner.cpp:27](../../../src/sound_bakery/core/object/object_owner.cpp) casts an owner to `sbk::engine::system`. This is the only one in the Sound Bakery library.
- [app.h](../../../src/gluten/app/app.h) (four) and [widget_subsystem.cpp](../../../src/gluten/subsystems/widget_subsystem.cpp) (one) are in Gluten, which keeps RTTI.

Dependencies of the Sound Bakery library may need RTTI on their own. Boost.Serialization identifies types with `typeid` by default; its non-RTTI mode requires an export key for every serialized class.


## Design

### Rough API

**sbk::class**:
```
auto get_name() -> sbk::result<eastl::string>;

auto get_properties() -> sbk::result<eastl::vector<sbk::property>>;
auto get_methods() -> sbk::result<eastl::vector<sbk::method>>;

auto set_property_value(sbk::property* property, sbk::variant* value) -> sbk::result<>;
```


The approach. Cover the areas that apply:

- **Runtime / audio thread:** what runs on the audio thread; allocations, locks,
  blocking calls.
- **Object lifetime:** creation, destruction, and what happens when an object is
  destroyed mid-playback.
- **Threading:** which thread owns which data and how it crosses threads.
- **API:** changes to the C API and higher-level wrappers.
- **Editor:** what the sound designer sees and does.
- **Serialization:** project and soundbank format changes; compatibility.
- **Performance:** memory and CPU budget.

## Alternatives considered

What else was considered and why it was rejected.

## Test cases

Derived from the goals and design, written before implementation.

- [ ] The Sound Bakery library target builds with RTTI disabled (`/GR-` on MSVC, `-fno-rtti` on GCC/Clang), enforced in CI.
- [ ] On MSVC, a `dynamic_cast` in the Sound Bakery library fails the build (`/we4541`), not just warns.
- [ ] The Sound Bakery public headers compile in a consumer target with RTTI disabled.
- [ ] Gluten and the editor apps still build and run with RTTI enabled while linking the RTTI-free library.
- [ ] Downcasting through reflection to the object's real type succeeds; downcasting to an unrelated type returns null or an error, with no compiler RTTI involved.

## Docs

Which docs this feature needs. Delete lines that do not apply.

- **ADR:** hard-to-reverse decisions or new patterns, written with the code.
- **Code-Standard:** new rules future code must follow.
- **Internals:** new or changed formats or structures (soundbank, project files).
- **API reference:** new or changed public API, documented in the headers.
- **Explanation:** concepts users need before they can use the feature.

## Open questions

- Does Boost.Serialization block disabling RTTI? Serialization refactoring is a non-goal, but if the serializer relies on `typeid`-based type identification, the library cannot drop RTTI without either switching Boost to its non-RTTI mode or deferring the RTTI goal.
