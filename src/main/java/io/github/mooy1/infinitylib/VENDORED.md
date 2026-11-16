Vendored from https://github.com/Riley31415/InfinityLib at commit 7e03c79 (GPL-3.0).

It was previously pulled from JitPack as a prebuilt jar compiled against an old Slimefun, which fails bytecode
verification on the Zapzaf Slimefun 26.3 fork (dough's CustomItemStack is no longer an ItemStack). Keeping the
source here lets it be compiled against the same Slimefun as SlimeTinker. lombok.config in this directory keeps
InfinityLib's fluent accessors scoped to this package.
