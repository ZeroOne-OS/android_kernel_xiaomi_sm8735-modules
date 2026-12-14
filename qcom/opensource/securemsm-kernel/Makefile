M=$(PWD)
SSG_MODULE_ROOT=$(KERNEL_SRC)/$(M)
INC=-I/$(M)/linux/*
KBUILD_OPTIONS+=SSG_MODULE_ROOT=$(SSG_MODULE_ROOT)
KBUILD_OPTIONS+=CONFIG_DISABLE_TEST_MODULES=y

# Own recipe so the catch-all rule below does not forward "all" to the
# kernel, which builds the kernel image on 6.12 instead of the modules.
all: modules
	@:

clean:
	rm -f *.cmd *.d *.mod *.o *.ko *.mod.c *.mod.o Module.symvers modules.order

%:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) $(INC) $@ $(KBUILD_OPTIONS)