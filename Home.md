Welcome to the SecurityCryptography wiki!

# How to prepare a release

## Update the version in source code

1. Update `AssemblyFileVersion` attribute in [src/Common/Common.Assembly.Info.cs](https://github.com/huguesv/SecurityCryptography/blob/main/src/Common/Common.AssemblyInfo.cs).
1. Update `Version` property in [src/Woohoo.Security.Cryptography/Woohoo.Security.Cryptography.csproj](https://github.com/huguesv/SecurityCryptography/blob/main/src/Woohoo.Security.Cryptography/Woohoo.Security.Cryptography.csproj).

## Build

1. Switch to the solution's Release configuration.
1. Build -> Rebuild All.
1. Test -> Run All Tests.
1. Commit changes and push to GitHub.
1. Verify that the [CI workflow](https://github.com/huguesv/SecurityCryptography/actions/workflows/build-and-test.yml) passes on GitHub.

## Upload to NuGet

1. Upload `src\Woohoo.Security.Cryptography\bin\Release\Woohoo.Security.Cryptography.*.nupkg` to [https://www.nuget.org/packages/Woohoo.Security.Cryptography](https://www.nuget.org/packages/Woohoo.Security.Cryptography).
