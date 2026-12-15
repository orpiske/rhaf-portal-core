# Wanaku WASM tool-handler feature

This crate comes from Wanaku revision `fd0d54f997910eafd5bafbb4de53bc945871f011`.
Core patches only this crate. Managed reconciliation preserves the compiled handler and
binding ID for unchanged definitions. It updates registry entries only when
their bindings change or need repair. Each update compiles a component path
once and shares the result among its bindings. See the accompanying Apache license.
