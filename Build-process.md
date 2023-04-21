# Build process

All these explanations are as of
[185cc2bc](https://github.com/pine64/OpenPineBuds/tree/185cc2bc296d6a041404245dec93e350aa7e50a1).

For now, they are described in reverse-chronological order (i.e. from
the last produced artifact to the first).

## Build process output (open_source.bin)

The build process is the result of calling `arm-none-eabi-objcopy -R
.trc_str -O binary open_source.elf open_source.bin`.

The program `arm-none-eabi-objcopy`, as the name suggests, copies a
binary file, but can also apply some transformations. Here, the arguments are:
* `-R .trc_str` which removes the section `.trc_str` (unknown why)
* `-O binary` which specifies the output format, here binary (i.e. an "actual" program)
* `open_source.elf` the input of `objcopy`
* `open_source.bin` the output of `objcopy`

An `.elf` file is simply a binary program, so this step just removes a
section from the actual binary `open_source.elf`.

## Actual binary production (open_source.elf)

The file `open_source.elf` is obtained via linking. The appropriate command is

`arm-none-eabi-gcc -o open_source.elf  -T _best1000.lds -static -mthumb -mcpu=cortex-m4 -mfpu=fpv4-sp-d16 -mfloat-abi=hard --specs=nano.specs -Wl,-X,--no-wchar-size-warning,--build-id,-Map=open_source.map,--gc-sections,--whole-archive   platform/built-in.a  services/built-in.a  apps/built-in.a  utils/cqueue/built-in.a  utils/list/built-in.a  services/multimedia/built-in.a  utils/intersyshci/built-in.a  utils/libc/built-in.a  rtos/built-in.a  utils/crash_catcher/built-in.a  utils/xyzmodem/built-in.a  config/built-in.a  utils/boot_struct/built-in.a build_info.o -Wl,--no-whole-archive -lstdc++ -lsupc++ -lm -lc -lgcc -lnosys -lstdc++ -lsupc++ -lm -lc -lgcc -lnosys`

As said above, gcc is here called to link (spoiler: static archive files). The arguments are:
* `-o open_source.elf` specifies the output file (matches with our expected output)
* `-T _best1000.lds` specifies a linker script, typical for embedded platforms where you want code and data to be at specific places
* `-static` disables dynamic linking
* `-mthumb` sets the default code generation mode to Thumb (a restricted, more compact subset of the ARM instruction set)
* `-mcpu=cortex-m4 -mfpu=fpv4-sp-d16 -mfloat-abi=hard` specifies details of the hardware platform (CPU, floating-point processor, use hardware instructions for floats)
* `--specs=nano.specs` Instructs GCC to use a "nano libraries" for the standard library, i.e. a smaller variant of the libc and consorts
* `-Wl,-X,--no-wchar-size-warning,--build-id,-Map=open_source.map,--gc-sections,--whole-archive` Arguments for the linker, in order:
  * Discard temporary local symbols (probably to save space)
  * ???
  * Generate a unique build-id to be added to the ELF file
  * Output a "map file" `open_source.map`, a file that explains where stuff is placed during the link process
  * Garbage collect sections to save space in the final executable; requires something like `-ffunction-sections` or `-fdata-sections` when generating object files
  * Forces the import of the whole archives listed below (why ?)
* `platform/built-in.a` ???
* `services/built-in.a` ???
* `apps/built-in.a` ???
* `utils/cqueue/built-in.a` Utility library for a `char` queue data structure
* `utils/list/built-in.a` Utility library for a linked list of `void*`
* `services/multimedia/built-in.a` ???
* `utils/intersyshci/built-in.a` ???
* `utils/libc/built-in.a` Re-definition of libc functions using `export_fn_rom`
* `rtos/built-in.a` The real-time kernel (RTX5)
* `utils/crash_catcher/built-in.a` Hardware Fault handler (useful for debugging ?)
* `utils/xyzmodem/built-in.a` Used for transferring something over UART ???
* `config/built-in.a` ???
* `utils/boot_struct/built-in.a` Something todo with the boot procedure maybe ???
* `build_info.o` Preprocessor magic to identify the build
* `-Wl,--no-whole-archive` Disables the previous `--whole-archive`(i.e. return to normal behaviour)
* `-lstdc++` Link to C++ runtime
* `-lsupc++` ???
* `-lm` Link to C math library
* `-lc` ???
* `-lgcc` Link to a core library for anything compiled with GCC
* `-lnosys` ???
* `-lstdc++ -lsupc++ -lm -lc -lgcc -lnosys` Repetitions that should be without effect
