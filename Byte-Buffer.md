Sometimes, though very rarely, you need to read from compressed files as byte arrays.

For example: [deserializing UnityFS bundles](https://imbushuo.net/blog/archives/505/)

Here's a crude example reading the first 4 fields.

```cs
ByteBuffer buffer = new ByteBuffer(new byte[] {
        0x55, 0x6E, 0x69, 0x74, 0x79, 0x46, 0x53, 0x00,
        0x06, 0x00, 0x00, 0x00,
        0x35, 0x2E, 0x78, 0x2E, 0x78, 0x00,
        0x32, 0x30, 0x31, 0x39, 0x2E, 0x34, 0x2E, 0x35, 0x66, 0x31, 0x00,
});
Console.WriteLine($"format: '{buffer.ReadNullTerminatedString()}'");
Console.WriteLine($"version: '{buffer.ReadInt32()}'");
Console.WriteLine($"playerVersion: '{buffer.ReadNullTerminatedString()}'");
Console.WriteLine($"engineVersion: '{buffer.ReadNullTerminatedString()}'");
```

Results in:
```
format: 'UnityFS'
version: '6'
playerVersion: '5.x.x'
engineVersion: '2019.4.5f1'
```