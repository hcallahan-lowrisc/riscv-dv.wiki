My own notes/thoughts about what is going on in riscv-dv.


***
## Run-time Configuration Options
(Adapted from [here](https://htmlpreview.github.io/?https://github.com/google/riscv-dv/blob/master/docs/build/singlehtml/index.html#document-configuration))

Option | Default | Description
--- | --- | ---
+num_of_tests                    | 1 | Number of assembly tests to be generated
+num_of_sub_program              | 5 | Number of sub-program in one test
+instr_cnt                       | 200 | Instruction count per test
+enable_page_table_exception     | 0 | Enable page table exception
+enable_unaligned_load_store     | 0 | Enable unaligned memory operations
+no_ebreak                       | 1 | Disable ebreak instruction
+no_wfi                          | 1 | Disable WFI instruction
+set_mstatus_tw                  | 0 | Enable WFI to be treated as illegal instruction
+no_dret                         | 1 | Disable dret instruction
+no_branch_jump                  | 0 | Disable branch/jump instruction
+no_csr_instr                    | 0 | Disable CSR instruction
+enable_illegal_csr_instruction  | 0 | Enable illegal CSR instructions
+enable_access_invalid_csr_level | 0 | Enable accesses to higher privileged CSRs
+enable_dummy_csr_write          | 0 | Enable some dummy CSR writes in setup routine
+enable_misaligned_instr         | 0 | Enable jumps to misaligned instruction addresses
+no_fence                        | 0 | Disable fence instruction
+no_data_page                    | 0 | Disable data page generation
+disable_compressed_instr        | 0 | Disable compressed instruction generation
+illegal_instr_ratio             | 0 | Number of illegal instructions every 1000 instr
+hint_instr_ratio                | 0 | Number of HINT instructions every 1000 instr
+boot_mode                       | m | m:Machine mode, s:Supervisor mode, u:User mode
+no_directed_instr               | 0 | Disable directed instruction stream
+require_signature_addr          | 0 | Set to 1 if test needs to talk to testbench
+signature_addr                  | 0 | Write to this addr to send data to testbench
+enable_interrupt                | 0 | Enable MStatus.MIE, used in interrupt test
+enable_timer_irq                | 0 | Enable xIE.xTIE, used to enable timer interrupts
+gen_debug_section               | 0 | Enables randomized debug_rom section
+num_debug_sub_program           | 0 | Number of debug sub-programs in test
+enable_ebreak_in_debug_rom      | 0 | Generate ebreak instructions inside debug ROM
+set_dcsr_ebreak                 | 0 | Randomly enable dcsr.ebreak(m/s/u)
+enable_debug_single_step        | 0 | Enable debug single stepping functionality
+randomize_csr                   | 0 | Fully randomize main CSRs (xSTATUS, xIE)
---                              |---| ---
+randomize_csr                   | 0 | Fully randomize main CSRs (xSTATUS, xIE**


***

## Class Reference / General Program Flow ##

As part of building the testbench, we pass the 'riscv_dv_extension' directory as a +incdir, which allows the code in that directory to be `\`include`-ed into the build. This is how the riscv_core_settings.sv file is ingested, as it is included within 'riscv_instr_pkg.sv'. All of the variables within that file then become available to any module which imports the pkg.
This mechanism is how the following attributes are set...
  * XLEN, NUM_GPR, NUM_HARTS,
  * SATP_MODE(=BARE), supported_privileged_mode[],
  * unsupported_instr[], support_unaligned_load_store,
  * supported_isa[$], supported_interrupt_mode[$], max_interrupt_vector_num
  * support_pmp, support_epmp, support_debug_mode,
  * num_of_kernel_data_pages, kernel_data_page_size,
  * implemented_csr[], custom_csr[],
  * implemented_interrupt[], implemented_exception[]

```bash title="Building the RIG"
xrun
    -64bit
    -access +rwc
    -f /home/harry/projects/ibex/vendor/google_riscv-dv/files.f
    +incdir+/home/harry/projects/ibex/dv/uvm/core_ibex/riscv_dv_extension
    +incdir+/home/harry/projects/ibex/vendor/google_riscv-dv/user_extension
    -q -sv -uvm
    -vlog_ext +.vh
    -I.
    -uvmhome CDNS-1.2
    -elaborate
    -l /home/harry/projects/ibex/dv/uvm/core_ibex/out/build/instr_gen/compile.log
    -xmlibdirpath /home/harry/projects/ibex/dv/uvm/core_ibex/out/build/instr_gen
```

After building the testbench, we invoke the Random Instruction Generator (RIG) with out simulator of choice.
Eg.
``` bash title="Running the RIG"
xrun
    -R
    -xmlibdirpath /home/harry/projects/ibex/dv/uvm/core_ibex/out/build/instr_gen
    -svseed 5151
    -svrnc rand_struct
    -nokey
    -l /tmp/tmpesue5jf_/gen.log
    +UVM_TESTNAME=riscv_instr_base_test
    +uvm_set_inst_override=riscv_asm_program_gen,ibex_asm_program_gen,uvm_test_top.asm_gen
    +signature_addr=8ffffffc
    +pmp_num_regions=16
    +pmp_granularity=0
    +tvec_alignment=8
    +num_of_tests=1
    +start_idx=0
    +asm_file_name=/tmp/tmpesue5jf_/test
    +require_signature_addr=1
    +gen_debug_section=1
    +no_ebreak=1
    +no_branch_jump=0
    +instr_cnt=10000
    +no_csr_instr=1
    +no_fence=1
    +num_of_sub_program=2
    +randomize_csr=1
    +enable_debug_single_step=1
```
The `+UVM_TESTNAME` selects between different testnames in the test/ directory, of which the use choices are...
  * riscv_instr_base_test #
  * riscv_rand_instr_test

These tests are the entry-point into the RIG, and call the following build_phase() and run_phase() in the base_test.

```verilog title="riscv_instr_base_test::build_phase()"
...
cfg = riscv_instr_gen_config::type_id::create("cfg");
`uvm_info(`gfn, "Create configuration instance...done", UVM_LOW)
...
end
```
This build_phase() constructs a riscv_instr_gen_config object *cfg*, which contain **most** (but not all) of the configuration knobs and parameters that drive and constrain the RIG. Upon creation (`create("cfg")` above), the uvm_cmdline_processor is used to pick up all the user +plusargs and then populate the class variables.
As well as the configuration knobs, the *riscv_instr_gen_config* object also contains rand fields which are populated with constraints based upon the plusarg-set variables. When `randomize_cfg()` is called in *run_phase()* below,
// google_riscv-dv/src/riscv_instr_gen_config.sv

```verilog title="riscv_instr_base_test::run_phase()"
for(int i = 0; i < cfg.num_of_tests; i++) begin
  string test_name;
  randomize_cfg();
  riscv_instr::create_instr_list(cfg);
  asm_gen = riscv_asm_program_gen::type_id::create("asm_gen", , `gfn);
  asm_gen.cfg = cfg;
  asm_gen.get_directed_instr_stream();
  test_name = $sformatf("%0s_%0d.S", asm_file_name, i+start_idx);
  apply_directed_instr();
  `uvm_info(`gfn, "All directed instruction is applied", UVM_LOW)
  asm_gen.gen_program();
  asm_gen.gen_test_file(test_name);
end
```
This run_phase() takes the
// google_riscv-dv/src/riscv_asm_program_gen.sv
