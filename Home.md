Welcome to the SecurityCryptography wiki!

# How to prepare a release

## Update the version in source code

- Update `AssemblyFileVersion` attribute in [src/Common/Common.Assembly.Info.cs](https://github.com/huguesv/SecurityCryptography/blob/main/src/Common/Common.AssemblyInfo.cs).
- Update `Version` property in [src/Woohoo.Security.Cryptography/Woohoo.Security.Cryptography.csproj](https://github.com/huguesv/SecurityCryptography/blob/main/src/Woohoo.Security.Cryptography/Woohoo.Security.Cryptography.csproj).

## Build and Upload

- Build release configuration.
- Upload to [https://www.nuget.org/packages/Woohoo.Security.Cryptography](https://www.nuget.org/packages/Woohoo.Security.Cryptography).
