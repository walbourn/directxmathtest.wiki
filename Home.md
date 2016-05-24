This is a repository for the test suite for DirectXMath on [GitHub](https://github.com/Microsoft/DirectXMath).

# Setup

* `cd mypath`
* `git clone https://github.com/Microsoft/DirectXMath.git`
* `cd DirectXMath`
* `git clone https://github.com/walbourn/directxmathtest.git Tests`

# math3
This is the main DirectXMath test suite which is a console application.

## Configurations

All configs use ``/fp:fast``.

All Release configs use ``/Ox``.

* **Debug/Release**: x86 builds with ``/arch:SSE2`` which is the default for x64
* **NI Debug/NI Release**: Same as Debug/Release but with ``_XM_NO_INTRINSICS_`` set
* **x87 Debug/X87 Release**: Same as NI Debug/NI Release with ``/arch:IA32`` set. Ignore the x64 platform for this config
* **AVX Debug/AVX Release**: Same as Debug/Release but with ``/arch:AVX``
* **AVX2 Debug/AVX2 Release**: Same as Debug/Release but with ``/arch:AVX2``

#ext
Testers for the Instruction Set extensions for guarded codepaths

#shmath
Tester for Spherical Harmonics helpers

#xdsp
Tester for XDSP Digital Signal Processing helper