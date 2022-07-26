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
