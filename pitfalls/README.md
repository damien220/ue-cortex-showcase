# UE5 C++ pitfalls

Eight short rules for Unreal C++ errors that are easy to hit and slow to diagnose. Each one comes from a real build failure in generated or hand-written project code. Free to use, with or without ue-cortex.

> **Check against your engine version.** These were seen on UE 5.7 and 5.8 builds. Unreal changes between releases, so treat each rule as a first thing to check, not a guarantee.

| # | Rule | Where it shows up |
|---|---|---|
| 1 | `ATTRIBUTE_ACCESSORS` is yours to define | Compile error in a GAS attribute set |
| 2 | An attribute set needs an owner and `InitAbilityActorInfo` | Attributes never change, no error |
| 3 | `UFUNCTION` signatures accept fewer types than C++ | Error in generated code, far from the cause |
| 4 | Locals must not shadow inherited members | Warning treated as an error |
| 5 | Initialiser order must match declaration order | Warning treated as an error |
| 6 | `PeripheralVisionAngleDegrees`, not `...Deg` | Unknown member on the sight config |
| 7 | Nav invoker radii are set through `SetGenerationRadii` | Protected member, wrong units |
| 8 | A replicated `TArray<UObject*>` needs registered subobjects | Client gets null or stale objects |

---

## 1. `ATTRIBUTE_ACCESSORS` is yours to define

**Symptom.** `ATTRIBUTE_ACCESSORS` is an undeclared identifier in your `UAttributeSet`.
**Cause.** The engine documents this macro in a comment in `AttributeSet.h` but does not define it. Each project defines its own.
**Fix.** Define it once in a header your attribute sets include.

```cpp
#define ATTRIBUTE_ACCESSORS(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_PROPERTY_GETTER(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_GETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_SETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_INITTER(PropertyName)
```

Also add `GameplayAbilities`, `GameplayTags` and `GameplayTasks` to `PublicDependencyModuleNames` in your `.Build.cs`.

## 2. An attribute set needs an owner and `InitAbilityActorInfo`

**Symptom.** Attributes stay at their defaults, effects do nothing, and there is no error.
**Cause.** The attribute set only works when it lives on the same actor as an Ability System Component, and that component has been told who owns it and who is its avatar.
**Fix.** Create the component on the owning actor (the character, or the player state for player-controlled pawns) and call `InitAbilityActorInfo(Owner, Avatar)` after possession. In multiplayer, do it on the server and again on the client when the owner replicates.

## 3. `UFUNCTION` signatures accept fewer types than C++

**Symptom.** A compile error inside `*.generated.h` or a signature mismatch, nowhere near the declaration that caused it.
**Cause.** The reflection system accepts a narrower set of types than C++ does. All of these are fine in plain C++ and in `UPROPERTY` members, but fail in a `UFUNCTION`:

- `TObjectPtr<T>` in a signature. Use `TObjectPtr<T>` for members and a raw `T*` in the signature. (Seen on UE 5.7: UHT rejected it in a function signature.)
- A `const` pointer return, such as `const AActor*`. The generated thunk assigns into a non-const pointer and fails with C2440.
- A pointer to a `USTRUCT`, such as `const FGameplayAbilityActorInfo*`. Pass a `const` reference instead.

**Fix.** Keep reflected signatures plain: raw `UObject*` pointers, struct references, simple value types.

## 4. Locals must not shadow inherited members

**Symptom.** C4458 "declaration hides class member", reported as an error.
**Cause.** Unreal builds treat shadowing as an error by default. Inherited names are easy to collide with: `Blackboard` on `AAIController`, `Character` on `AController`.
**Fix.** Rename the local (`LocalBlackboard`, `ControlledCharacter`). Do not suppress the warning.

## 5. Initialiser order must match declaration order

**Symptom.** A reorder warning, stopped as an error, on a constructor that looks correct.
**Cause.** Members are initialised in the order they are declared in the class, not the order in the initialiser list. The compiler warns when the two differ, and the build treats warnings as errors.
**Fix.** Write the initialiser list in declaration order.

## 6. `PeripheralVisionAngleDegrees`, not `...Deg`

**Symptom.** "Class has no member" on a sight config.
**Cause.** The property on `UAISenseConfig_Sight` is spelled `PeripheralVisionAngleDegrees`. A shortened name is a guess that does not compile.
**Fix.** Use the full name; read the header before assuming a property name.

## 7. Nav invoker radii are set through `SetGenerationRadii`

**Symptom.** Compile error on assigning the radius directly, or invokers that generate far too little or far too much navmesh.
**Cause.** The radii on `UNavigationInvokerComponent` are protected. The setter takes two radii, generation and removal, in Unreal units (centimetres).
**Fix.**

```cpp
Invoker->SetGenerationRadii(/*Generation*/ 3000.f, /*Removal*/ 4000.f);
```

Keep removal larger than generation, or tiles will be created and destroyed repeatedly.

## 8. A replicated `TArray<UObject*>` needs registered subobjects

**Symptom.** The array replicates, but clients see null entries or objects that never update.
**Cause.** Replicating a pointer to a `UObject` does not replicate the object. Each replicated subobject must be registered with its owning actor or component.
**Fix.** Register every object you put in the array with the owner (`AddReplicatedSubObject` on UE 5.1 and later, `ReplicateSubobjects` on older engines), and unregister it when you remove it.

---

Licence: MIT, see `LICENSE`.

---

> **Honest scope.** ue-cortex covers roughly 50-65% of the engineering scaffolding of a new project. Art, level design, tuning and polish are human work, and the assistant cannot play the game. UE 5.8 only.
