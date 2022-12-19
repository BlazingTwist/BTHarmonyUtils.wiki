The InstructionSearcher functions very similarly to CodeReplacementPatches, except for two things:
* It never changes code.
* It returns the matching CodeInstructions for you.

### Example

Given this code
```cs
public class ExampleClass {
    private static bool Condition1() {
        /* ... */
    }

    public void ExampleMethod() {
        Console.WriteLine("msg0");
        if (Condition1()) {
            Console.WriteLine("msg1");
        } else {
            Console.WriteLine("msg2");
        }
        Console.WriteLine("msg3");
    }
}
```

We want to transpile `if (Condition1()) {` into `if (Condition1() && MyCondition()) {`

Transpiler:

```cs
[HarmonyPatch(declaringType: typeof(Example_Class))]
public class Example_Patch {
    private static readonly ManualLogSource logger = Logger.CreateLogSource(nameof(Example_Patch));

    [HarmonyPatch(methodName: nameof(Example_Class.ExampleMethod))]
    [HarmonyTranspiler]
    private static IEnumerable<CodeInstruction> Reload_Transpiler(IEnumerable<CodeInstruction> codeInstructions) {
        List<CodeInstruction> instructions = codeInstructions.ToList();

        MethodInfo condition1 = AccessTools.DeclaredMethod(typeof(Example_Class), "Condition1");

        List<List<CodeInstruction>> searchInstructions = new InstructionSearcher(
                expectedMatches: 1,
                searchMasks: new[] {
                        new SearchMask(InstructionMask.MatchInstruction(OpCodes.Call, condition1)),
                        new SearchMask(InstructionMask.MatchOpCode(OpCodes.Brfalse), true),
                }
        ).DoSearchSafe(instructions, logger);
        
        // InstructionSearcher guarantees that there is exactly 1 sequence in searchInstructions, because 'expectedMatches == 1'.
        // it also guarantees that each sequence has exactly one Instruction, because only one searchMask has 'copyToResult == true'.
        object branchLabel = searchInstructions[0][0].operand;

        MethodInfo myCondition = SymbolExtensions.GetMethodInfo(() => MyCondition());

        CodeReplacementPatch patch = new CodeReplacementPatch(
                expectedMatches: 1,
                prefixInstructions: new[] {
                        InstructionMask.MatchInstruction(OpCodes.Call, condition1),
                        InstructionMask.MatchOpCode(OpCodes.Brfalse),
                },
                insertInstructions: new[] {
                        new CodeInstruction(OpCodes.Call, myCondition),
                        new CodeInstruction(OpCodes.Brfalse, branchLabel),
                }
        );
        patch.ApplySafe(instructions, logger);

        return instructions;
    }

    private static bool MyCondition() {
        /* ... */
    }
}
```

<br/>

### See also:

* [Instruction Mask](https://github.com/BlazingTwist/BTHarmonyUtils/wiki/Instruction-Mask) - recommended for matching CodeInstructions
* [Transpiler Patch](https://github.com/BlazingTwist/BTHarmonyUtils/wiki/Transpiler-Patch) - transpilers go hand in hand with InstructionSearch