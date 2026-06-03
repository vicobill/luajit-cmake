平台支持矩阵
平台	参数	架构	JIT	FFI	产物	VM模式
Linux/BSD	auto/空	x64/x86/arm/arm64...	ON	ON	luajit + .a + .so	elfasm
macOS	auto	x64/arm64	ON	ON	luajit + .a + .dylib	machasm
Windows	auto/windows	x64/x86	ON	ON	luajit.exe + lua51.dll	peobj
Nintendo Switch 32	nx32	arm	OFF	OFF	libluajit_nx32.a	elfasm
Nintendo Switch 64	nx64	arm64	OFF	OFF	libluajit_nx64.a	elfasm
PS4	ps4	x64	OFF	OFF	libluajit_ps4.a	elfasm
PS5	ps5	x64	OFF	OFF	libluajit_ps5.a	elfasm
PS Vita	psvita	arm	OFF	OFF	libluajit.a	elfasm
Xbox One	xb1	x64	ON	ON	luajit.lib	peobj
Xbox 360	xedk	ppc	OFF	OFF	luajit20.lib	peobj