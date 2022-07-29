## riscv_asm_program_gen
``` verilog
class riscv_asm_program_gen extends uvm_object;

   riscv_instr_gen_config              cfg;
   riscv_data_page_gen                 data_page_gen;
   // User mode programs
   riscv_instr_sequence                main_program[NUM_HARTS];
   riscv_instr_sequence                sub_program[NUM_HARTS][];
   riscv_asm_program_gen               debug_rom;
   // Kernel programs
   // These programs are called in the interrupt/exception handling routine based on the privileged
   // mode settings. For example, when the interrupt/exception is delegated to S-mode, if both SUM
   // and MPRV equal 1, kernel program can fetch/load/store from U-mode pages,
   // umode_program is designed for this purpose. There can be other cases that
   // instruction can only be fetched from S-mode pages but load/store can access U-mode pages, or
   // everything needs to be in S-mode pages.
   riscv_instr_sequence                umode_program;
   riscv_instr_sequence                smode_program;
   riscv_instr_sequence                smode_lsu_program;
   riscv_instr_stream                  directed_instr[];
   string                              instr_stream[$];
   riscv_callstack_gen                 callstack_gen;
   riscv_privileged_common_seq         privil_seq;
   // Directed instruction ratio, occurance per 1000 instructions
   int unsigned                        directed_instr_stream_ratio[string];
   riscv_page_table_list#(SATP_MODE)   page_table_list;
   int                                 hart;

  virtual function void gen_program();
  virtual function void gen_kernel_sections(int hart);
  virtual function void gen_kernel_program(int hart, riscv_instr_sequence seq);
  virtual function void gen_sub_program(int hart,
                                        ref riscv_instr_sequence sub_program[],
                                        ref string sub_program_name[$],
                                        input int num_sub_program,
                                        bit is_debug = 1'b0,
                                        string prefix = "sub");
  virtual function void gen_callstack(riscv_instr_sequence main_program,
                                      ref riscv_instr_sequence sub_program[],
                                      ref string sub_program_name[$],
                                      input int num_sub_program);
  virtual function void insert_sub_program(ref riscv_instr_sequence sub_program[],
  virtual function void gen_program_header();
  virtual function void gen_program_end(int hart);
  virtual function void gen_data_page_begin(int hart);
  virtual function void gen_data_page(int hart, bit is_kernel = 1'b0, bit amo = 0);
  virtual function void gen_stack_section(int hart);
  virtual function void gen_kernel_stack_section(int hart);
  virtual function void gen_init_section(int hart);
  virtual function void setup_misa();
  virtual function void core_is_initialized();
  virtual function void gen_dummy_csr_write();
  virtual function void init_gpr();
  virtual function void init_vec_gpr();
  virtual function void init_floating_point_gpr();
  virtual function void init_floating_point_gpr_with_spf(int int_floating_gpr);
  virtual function void init_floating_point_gpr_with_dpf(int int_floating_gpr);
  virtual function bit [XLEN-1:0] get_rand_spf_value();
  virtual function bit [XLEN-1:0] get_rand_dpf_value();
  virtual function void gen_test_done();
  virtual function void gen_register_dump(ref string instr[$]);
  virtual function void pre_enter_privileged_mode(int hart);
  virtual function void gen_privileged_mode_switch_routine(int hart);
  virtual function void setup_epc(int hart);
  virtual function void setup_pmp(int hart);
  virtual function void gen_pmp_csr_write(int hart);
  virtual function void setup_custom_csrs(int hart);
  virtual function void init_custom_csr(ref string instr[$]);
  virtual function void gen_delegation(int hart);
  virtual function void gen_delegation_instr(int hart,
                                             privileged_reg_t edeleg,
                                             privileged_reg_t ideleg,
                                             bit edeleg_enable[exception_cause_t],
                                             bit ideleg_enable[interrupt_cause_t]);
  virtual function void trap_vector_init(int hart);
  virtual function void gen_all_trap_handler(int hart);
  virtual function void gen_trap_handlers(int hart);
  virtual function void gen_trap_handler_section(int hart,
                                                 string mode,
                                                 privileged_reg_t cause, privileged_reg_t tvec,
                                                 privileged_reg_t tval, privileged_reg_t epc,
                                                 privileged_reg_t scratch, privileged_reg_t status,
                                                 privileged_reg_t ie, privileged_reg_t ip);
  virtual function void gen_interrupt_vector_table(int              hart,
                                                   string           mode,
                                                   privileged_reg_t status,
                                                   privileged_reg_t cause,
                                                   privileged_reg_t ie,
                                                   privileged_reg_t ip,
                                                   privileged_reg_t scratch,
                                                   ref string       instr[$]);
  virtual function void gen_ecall_handler(int hart);
  virtual function void gen_ebreak_handler(int hart);
  virtual function void gen_illegal_instr_handler(int hart);
  virtual function void gen_instr_fault_handler(int hart);
  virtual function void gen_load_fault_handler(int hart);
  virtual function void gen_store_fault_handler(int hart);
  virtual function void create_page_table(int hart);
  virtual function void gen_page_table_section(int hart);
  virtual function void gen_plic_section(ref string interrupt_handler_instr[$]);
  virtual function void gen_interrupt_handler_section(privileged_mode_t mode, int hart);
  virtual function void format_section(ref string instr[$]);
  virtual function void gen_section(string label, string instr[$]);
  virtual function void dump_perf_stats(ref string instr[$]);
          function void gen_test_file(string test_name);
          function void gen_signature_handshake(ref string instr[$],
  virtual function void add_directed_instr_stream(string name, int unsigned ratio);
  virtual function void get_directed_instr_stream();
  virtual function void generate_directed_instr_stream(input int hart,
                                                       input string label,
                                                       input int unsigned original_instr_cnt,
                                                       input int unsigned min_insert_cnt = 0,
                                                       input bit kernel_mode = 0,
                                                       output riscv_instr_stream instr_stream[]);
  virtual function void gen_debug_rom(int hart);
  virtual function void randomize_vec_gpr_and_csr();

end class
```

## riscv_instr_sequence
``` verilog
class riscv_instr_sequence extends uvm_sequence;

  int unsigned             instr_cnt;            // Instruction count of this sequence
  riscv_push_stack_instr   instr_stack_enter;    // Stack push instructions for sub-programs
  riscv_pop_stack_instr    instr_stack_exit;     // Stack pop instructions for sub-programs
  riscv_rand_instr_stream  instr_stream;         // Main instruction streams
  bit                      is_main_program;      // Type of this sequence (main or sub program)
  bit                      is_debug_program;     // Indicates whether sequence is debug program
  string                   label_name;           // Label of the sequence (program name)
  riscv_instr_gen_config   cfg;                  // Configuration class handle
  string                   instr_string_list[$]; // Save the instruction list in string format
  int                      program_stack_len;    // Stack space allocated for this program
  riscv_instr_stream       directed_instr[];     // List of all directed instruction stream
  riscv_illegal_instr      illegal_instr;        // Illegal instruction generator
  int                      illegal_instr_pct;    // Percentage of illegal instruction
  int                      hint_instr_pct;       // Percentage of HINT instruction

  virtual function void gen_instr(bit is_main_program, bit no_branch = 1'b0);
          function void gen_stack_enter_instr();
          function void gen_stack_exit_instr();
  virtual function void post_process_instr();
          function void insert_jump_instr(string target_label, int idx);
  virtual function void generate_instr_stream(bit no_label = 1'b0);
          function void generate_return_routine(string prefix);
          function void insert_illegal_hint_instr();

endclass
```

## riscv_instr_stream
``` verilog
class riscv_instr_stream extends uvm_object;

  riscv_instr           instr_list[$];
  int unsigned          instr_cnt;
  string                label = "";
  // User can specify a small group of available registers to generate various hazard condition
  rand riscv_reg_t      avail_regs[];
  // Some additional reserved registers that should not be used as rd register
  // by this instruction stream
  riscv_reg_t           reserved_rd[];
  int                   hart;
          function void initialize_instr_list(int unsigned instr_cnt);
  virtual function void create_instr_instance();
          function void insert_instr(riscv_instr instr, int idx = -1);
          function void insert_instr_stream(riscv_instr new_instr[], int idx = -1, bit replace = 1'b0);
          function void mix_instr_stream(riscv_instr new_instr[], bit contained = 1'b0);
          function string convert2string();

endclass

class riscv_rand_instr_stream extends riscv_instr_stream;

  riscv_instr_gen_config  cfg;
  bit                     kernel_mode;
  riscv_instr_name_t      allowed_instr[$];
  int unsigned            category_dist[riscv_instr_category_t];

  virtual function void create_instr_instance();
  virtual function void setup_allowed_instr(bit no_branch = 1'b0, bit no_load_store = 1'b1);
  virtual function void randomize_avail_regs();
          function void setup_instruction_dist(bit no_branch = 1'b0, bit no_load_store = 1'b1);
  virtual function void gen_instr(bit no_branch = 1'b0, bit no_load_store = 1'b1,
          function void randomize_instr(output riscv_instr instr,
          function void randomize_gpr(riscv_instr instr);
          function void add_init_vector_gpr_instr(riscv_vreg_t gpr, bit [XLEN-1:0] val);

endclass
```
