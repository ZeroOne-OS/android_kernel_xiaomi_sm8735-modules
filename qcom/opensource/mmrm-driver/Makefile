KBUILD_OPTIONS+= MMRM_ROOT=$(KERNEL_SRC)/$(M)

# Own recipe so the catch-all rule below does not forward "all" to the
# kernel, which builds the kernel image on 6.12 instead of the modules.
all: modules
	@:

modules:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) modules $(KBUILD_OPTIONS)

modules_install:
	$(MAKE) INSTALL_MOD_STRIP=1 -C $(KERNEL_SRC) M=$(M) modules_install

%:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) $@ $(KBUILD_OPTIONS)

clean:
	rm -f *.o *.ko *.mod.c *.mod.o *~ .*.cmd Module.symvers
	rm -rf .tmp_versions