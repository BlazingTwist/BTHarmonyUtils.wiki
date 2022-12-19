The InstructionMask class has several static Factory Methods to make your code easier to read.  
Let's explore how we can use them to match various CodeInstructions:

<table>
<tr><th>FactoryMethod</th><th align="center">CodeInstruction(Ldarg, 5)</th><th align="center">CodeInstruction(Ldloc, 5)</th><th align="center">CodeInstruction(Ldloc, 4)</th></tr>
<tr><td>MatchAny</td><td colspan=3 align="center">()</td></tr>
<tr><td>MatchOpCodes</td><td colspan=3 align="center">(Ldarg, Ldfld)</td></tr>
<tr><td>MatchOperands</td><td colspan=3 align="center">(5, 4)</td></tr>
<tr><td>MatchOperand</td><td colspan=2 align="center">(5)</td><td align="center">(4)</td></tr>
<tr><td>MatchOpCode</td><td align="center">(Ldarg)</td><td colspan=2 align="center">(Ldloc)</td></tr>
<tr><td>MatchInstruction</td><td align="center">(Ldarg, 5)</td><td align="center">(Ldloc, 5)</td><td align="center">(Ldloc, 4)</td></tr>
<tr><td>MatchCodeInstruction</td><td align="center">(CodeInstruction(Ldarg, 5))</td><td align="center">(CodeInstruction(Ldloc, 5))</td><td align="center">(CodeInstruction(Ldloc, 4))</td></tr>
</table>

<br/>

### See also:

* [Instruction Simplifier](https://github.com/BlazingTwist/BTHarmonyUtils/wiki/Instruction-Simplifier) - simplification rules apply to InstructionMasks.
* [Midfix Patch](https://github.com/BlazingTwist/BTHarmonyUtils/wiki/Midfix-Patch) - supports InstructionMasks
* [Transpiler_Patch](https://github.com/BlazingTwist/BTHarmonyUtils/wiki/Transpiler-Patch) - supports InstructionMasks
* [Instruction_Search](https://github.com/BlazingTwist/BTHarmonyUtils/wiki/Instruction-Search) - supports InstructionMasks