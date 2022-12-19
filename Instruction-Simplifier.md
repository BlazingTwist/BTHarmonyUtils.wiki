To improve patch reliability, all CodeInstructions will be simplified when testing for equality.

This table shows all simplifications:

|Simplified|Original|
|:---|:---|
|Ldarg_S \<arg>|Ldarg \<arg><br/>Ldarg_0<br/>Ldarg_1<br/>Ldarg_2<br/>Ldarg_3|
|Ldloc_S \<local>|Ldloc \<local><br/>Ldloc_0<br/>Ldloc_1<br/>Ldloc_2<br/>Ldloc_3|
|Stloc_S \<local>|Stloc \<local><br/>Stloc_0<br/>Stloc_1<br/>Stloc_2<br/>Stloc_3|
|Ldc_I4_S \<i4>|Ldc_I4 \<i4><br/>Ldc_I4_0<br/>Ldc_I4_1<br/>Ldc_I4_2<br/>Ldc_I4_3<br/>Ldc_I4_4<br/>Ldc_I4_5<br/>Ldc_I4_6<br/>Ldc_I4_7<br/>Ldc_I4_8<br/>Ldc_I4_M1|
|Leave_S|Leave|
|Br_S|Br|
|Brfalse_S|Brfalse|
|Brtrue_S|Brtrue|
|Beq_S|Beq|
|Bne_Un_S|Bne_Un|
|Bge_S|Bge<br/>Bge_Un<br/>Bge_Un_S|
|Ble_S|Ble<br/>Ble_Un<br/>Ble_Un_S|
|Bgt_S|Bgt<br/>Bgt_Un<br/>Bgt_Un_S|
|Blt_S|Blt<br/>Blt_Un<br/>Blt_Un_S|
|Call|Callvirt<br/>Calli|

That means, for example, that `new CodeInstruction(OpCodes.Ldarg_1)` and `new CodeInstruction(OpCodes.Ldarg, 1)` will be treated as equal.

<br/>

### CodeInstruction != CodeInstruction

There is one more rule for comparing two CodeInstructions.  
Let's call the instructions we're searching **on** `program` and the instructions we're searching **for** `search`.

`null`s in program-Instructions *only match `null`s* in search-Instructions.  
**But** `null`s in search-Instructions *match anything* in program-Instructions.

For example, these Instructions are treated as equal:
|Program|Search|
|:---|:---|
|Ldfld \<field>|Ldfld \<field>|
|Ldfld \<field>|Ldfld null|
|Ldfld \<field>|null \<field>|
|Ldfld \<field>|null null|

But these are **not** equal:
|Program|Search|
|:---|:---|
|Ldfld null|Ldfld \<field>|
|null \<field>|Ldfld \<field>|
|null null|Ldfld \<field>|

<br/>

### Instruction-Simplification is used by

* [Instruction Masks](https://github.com/BlazingTwist/BTHarmonyUtils/wiki/Instruction-Mask)
* [Midfix Patches](https://github.com/BlazingTwist/BTHarmonyUtils/wiki/Midfix-Patch)
* [Transpiler Patches](https://github.com/BlazingTwist/BTHarmonyUtils/wiki/Transpiler-Patch)