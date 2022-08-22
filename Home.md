My own notes/thoughts about what is going on in riscv-dv.
Not official, checked or even correct.

<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Questions to Document](#questions-to-document)
- [Run-time Configuration Options](#run-time-configuration-options)
- [riscv_instr parameters](#riscv_instr-parameters)
- [Class Reference / General Program Flow](#class-reference--general-program-flow)
    - [convert2asm() - 'Making the final stringified-statements'](#convert2asm---making-the-final-stringified-statements)
    - [Constructing the randomized streams of riscv_instr objects](#constructing-the-randomized-streams-of-riscv_instr-objects)
    - [Final Instruction Counts](#final-instruction-counts)
- [Top-Down Program Flow](#top-down-program-flow)
    - [Building the RIG](#building-the-rig)
    - [Running the RIG](#running-the-rig)
    - [riscv_instr_base_test::build_phase()](#riscv_instr_base_testbuild_phase)
    - [riscv_instr_base_test::run_phase()](#riscv_instr_base_testrun_phase)
        - [asm_gen.gen_program()](#asm_gengen_program)
- [Directed Instruction Streams](#directed-instruction-streams)
    - [google_riscv-dv/test/riscv_instr_test_lib.sv:31](#google_riscv-dvtestriscv_instr_test_libsv31)
        - [asm_gen.generate_directed_instr_stream](#asm_gengenerate_directed_instr_stream)
    - [classref](#classref)
- [Main Class Variables / Classref](#main-class-variables--classref)
    - [-](#-)
    - [riscv_instr_sequence.sv](#riscv_instr_sequencesv)
    - [riscv_instr_stream.sv](#riscv_instr_streamsv)

<!-- markdown-toc end -->


### Questions to Document
* How does the directed_instruction_streams work?
* Where exactly does the randomization take place per insn/stream/class?
* Whats up with almost all src files being `include`'d at the bottom of riscv_instr_pkg.sv?
    * This is how almost every src file has access to scoped attributes of other files
    * Including the instruction files in this way is how macros get called to register the instructions.
* How does `+instr_cnt` work?
    * The `+instr_cnt` plusarg only controls the length of the \<main\> section, or the \<main\> section + all \<subprogram\> sections if enabled.
    * If directed_instr_streams are added, this is **on-top** of the `+instr_cnt` limit, so the length of the final program can be much longer.
* Definition of an atomic instruction stream in RISCV-DV:
  > A sequence of instructions which must be executed in-order. // src/riscv_instr_sequence.sv:124
  If `riscv_instr.atomic = 1'b0`, this **does not** mean the instruction is from the RVA "Standard Extension for Atomic Instructions". It means that the marked instruction is part of a sequence of instructions that must be executed atomically, ie. in the original order of the series. It is a marker to stop later post-processing steps from breaking this requirement, eg. by inserting illegal instructions.
* Why does the current implementation only try to randomly insert RVC.HINT instructions? RVI.HINTs are also in the spec...
* Where is riscv_instr.imm_str used?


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
+no_csr_instr                    | 0 | Disable any CSR instructions from being randomly generated. This works by preventing `instr_category[CSR]` from being added to the basic instruction pool that all randomized isntr streams pull from in `riscv_rand_instr_stream::randomize_instr()`. This does not affect directed instruction streams, and csr instructions are still generated for all initialization code and handlers.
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
+enable_debug_single_step        | 0 | Enable debug single stepping functionality. If +gen_debug_section=1, this plusarg inserts a small assembly snippet near the start of the debug_rom, which ensures that DCSR.step is set to 1 for the next [10:50] dret instructions. Therefore, whenever the hart enters debug mode we will single-step over the next [10:50] instructions.
+randomize_csr                   | 0 | Fully randomize the main CSRs (xSTATUS, xIE) during the startup initialization routine `riscv_privileged_common_seq::enter_privileged_mode()`. This only sets the startup values of these registers, they are freely changed after this.
+bare_program_mode               | 0 | Generate a bare program without any init/exit/error handling/page table routines. The generated program can be integrated with a larger program. Note that the bare mode program is not expected to run in standalone mode

***
## riscv_instr parameters
(Annotated from `src/isa/riscv_instr.sv`)

``` verilog
class riscv_instr extends uvm_object;

  // Static-Variables are populated before any instructions are generated, as a way to
  // parameterize the test to only the set of instructions that are valid.
  ////STATIC////

  // instr_registry[] is populated by the static method 'riscv_instr::register()', which
  // is called as part of a macro '`define INSTR_BODY()' run when each instruction file is
  // `include'd at the end of riscv_instr_pkg.sv
  // Holds a list of all instructions we know about.
  static bit                 instr_registry[riscv_instr_name_t];

  // Takes the instr_registry[] list and filters out any instructions that don't match
  // the `riscv_instr_gen_config cfg` object specified for the current test.
  // E.g. filter to match ISA extensions, XLEN,
  // Holds a list of all instructions that are valid to be randomly selected for the
  // configuration of this test.
  static riscv_instr_name_t  instr_names[$];

  // Use the following groups to help filter in/out instructions by additional metrics, such
  // as test-specific groups, categories, etc.
  // Categorized instruction lists
  static riscv_instr_name_t  instr_group[riscv_instr_group_t][$];
  static riscv_instr_name_t  instr_category[riscv_instr_category_t][$];
  static riscv_instr_name_t  basic_instr[$];
  static riscv_instr         instr_template[riscv_instr_name_t];
  ////STATIC////

  // Copy a handle to the test-level config object (see riscv_instr_stream::randomize_instr()::L252)
  riscv_instr_gen_config     m_cfg;

  // These attributes are populated when the instruction is registered by the macros
  // in 'riscv_defines.svh'. They can be used as additional metadata for filtering and matching
  // against the instruction when generating the test.
  // Instruction attributes
  riscv_instr_group_t        group;      // (RV32I, RV128C, RV32FC, etc.)
  riscv_instr_format_t       format;     // (J_FORMAT, S_FORMAT, CIW_FORMAT, etc.)
  riscv_instr_category_t     category;   // (LOAD, SHIFT, BRANCH, SYSTEM, CHANGELEVEL, etc.)
  riscv_instr_name_t         instr_name; // (LUI, JAL, ORI, CSRRS, CRC32_D, etc.)
  imm_t                      imm_type;   // (IMM, UIMM, NZUIMM etc.)
  bit [4:0]                  imm_len;    // (5,6,7,8,11,12,20 etc.)

  // Operands
  rand bit [11:0]            csr;
  rand riscv_reg_t           rs2;
  rand riscv_reg_t           rs1;
  rand riscv_reg_t           rd;
  rand bit [31:0]            imm;

  // Helper fields
  ////HELPER////
  // Used when sign-extending the immediate (see riscv_instr::extend_imm())
  bit [31:0]                 imm_mask = 32'hFFFF_FFFF;
  // UNUSED
  bit                        is_branch_target;
  // Mark the instr that it has a label, so construct the prefix to contain the label string
  // Works in tandem with 'string label;'.
  bit                        has_label = 1'b1;
  // Instruction label for the line of assembly. Ie. as a jump target.
  // Works in tandem with 'bit has_label;'
  string                     label;
  // The definition of an atomic instruction stream here is a sequence of instructions which
  // must be executed in-order.
  // Mark all instructions in a stream as instr.atomic = 1'b1 to define it as atomic.
  bit                        atomic = 0;
  // This variable is used within 'riscv_instr_sequence::post_randomize()' when assigning
  // branch-targets. At this point, if any branch instructions do not have a target, the
  // code there assigns a branch target to guarantee forward-progress.
  bit                        branch_assigned;
  // UNUSED
  bit                        process_load_store = 1'b1;
  // Compressed instructions set this true. Used, for example, to ensure the PC remains on a
  // valid instuction-boundary when inserting new instructions into a stream.
  bit                        is_compressed;
  // Marks instruction as illegal. Currently UNUSED.
  // I think that the fn riscv_instr_sequence::insert_illegal_hint_instr() was intended to use
  // this marker, but currently it does not.
  bit                        is_illegal_instr;
  // Currently UNUSED. Same as above.
  bit                        is_hint_instr;
  // UNUSED
  bit                        is_floating_point;
  // Stores the immediate of the instruction as a string. Integer values are first converted
  // to strings in riscv_instr::update_imm_str().
  // Used for instructions where the immediate may be a label/symbol. eg. a branch target.
  // Also useful for 'la' pseudoinstruction.
  // function void   update_imm_str -> imm_str = $sformatf("%0d", $signed(imm));
  // function string get_imm()      -> return imm_str;
  string                     imm_str;
  // Comment to print at the end of the assembly line
  string                     comment;
  bit                        is_local_numeric_label;
  // Used to order a sequnce of instructions. Can be used as a UUID.
  int                        idx = -1;
  bit                        has_rs1 = 1'b1;
  bit                        has_rs2 = 1'b1;
  bit                        has_rd = 1'b1;
  bit                        has_imm = 1'b1;
  ////HELPER////

  `uvm_object_utils(riscv_instr)
  `uvm_object_new

  static  function bit         register(riscv_instr_name_t instr_name);
  static  function void        create_instr_list(riscv_instr_gen_config cfg);
  virtual function bit         is_supported(riscv_instr_gen_config cfg);
  static  function riscv_instr create_instr(riscv_instr_name_t instr_name);
  static  function void        build_basic_instruction_list(riscv_instr_gen_config cfg);
  static  function riscv_instr get_rand_instr(riscv_instr instr_h = null,
  static  function riscv_instr get_load_store_instr(riscv_instr_name_t load_store_instr[$] = {});
  static  function riscv_instr get_instr(riscv_instr_name_t name);
  virtual function void        set_rand_mode();
          function void        pre_randomize();
  virtual function void        set_imm_len();
  virtual function void        extend_imm();
          function void        post_randomize();
  virtual function string      convert2asm(string prefix = "");
          function bit [6:0]   get_opcode();
  virtual function bit [2:0]   get_func3();
          function bit [6:0]   get_func7();
  virtual function string      convert2bin(string prefix = "");
  virtual function string      get_instr_name();
          function bit [2:0]   get_c_gpr(riscv_reg_t gpr);
  virtual function string      get_imm();
  virtual function void        clear_unused_label();
  virtual function void        update_imm_str();
```

***

## Class Reference / General Program Flow ##

RISCV-DV uses a randomization strategy where a 'program' is composed of a number of 'instr_sequence' and 'instr_stream' objects. The final assembly is populated into a variable `string instr_stream[$]`, which is a list of strings, one string per line of assembly.
Some operations/routines push directly into the final list of strings, e.g.
``` verilog
// google_riscv-dv/src/riscv_asm_program_gen.sv:334
instr_stream.push_back($sformatf("jalr x0, x%0d, 0", cfg.scratch_reg));
```
Some operations produce complex, nested sequence and stream objects, which are randomized once at the top level, and then iterated over to extract a final list of strings which is the raw assembly. The main program structure is composed of three object types :
* riscv_asm_program_gen
* riscv_instr_sequence
* riscv_instr_stream

There are two `riscv_asm_program_gen` objects instantiated in the process of generating a test...
``` verilog
// riscv_instr_base_test.sv
   riscv_asm_program_gen               asm_gen;
// riscv_asm_program_gen.sv
   riscv_asm_program_gen               debug_rom;      // N.B. Recursive
```

There are two main `riscv_instr_sequence` objects instantiated per `riscv_asm_program_gen` object as member variables, which is the variable 'main_program' and the array 'sub_program[]', with a total number of '1 + sub_program_cnt'.
``` verilog
// riscv_asm_program_gen.sv
   riscv_instr_sequence                main_program[NUM_HARTS];
   riscv_instr_sequence                sub_program[NUM_HARTS][];
// (optional kernel programs)
   riscv_instr_sequence                umode_program;
   riscv_instr_sequence                smode_program;
   riscv_instr_sequence                smode_lsu_program;
```

Each `riscv_instr_sequence` object contains a number of stream-like objects, derived from `riscv_instr_stream`:
``` verilog
// riscv_instr_sequence.sv
   riscv_push_stack_instr   instr_stack_enter;    // Stack push instructions for sub-programs
   riscv_pop_stack_instr    instr_stack_exit;     // Stack pop instructions for sub-programs
   riscv_rand_instr_stream  instr_stream;         // Main instruction streams
   riscv_instr_stream       directed_instr[];     // List of all directed instruction streams
```

And each `riscv_instr_stream` object contains a queue of `riscv_instr` objects.
``` verilog
// riscv_instr_stream.sv
   riscv_instr           instr_list[$];
```

### convert2asm() - 'Making the final stringified-statements'

Fundamentally, the program generation consists of creating, configuring and constraining the uvm_objects as described, then calling `2asm()` functions that construct the finalized assembly language statements. Each line is pushed into a queue of strings, which can be at different intermediate levels, as shown in the code block below.
``` verilog
// riscv_asm_program_gen.sv
   string                   instr_stream[$];       // Queue of str
// riscv_instr_sequence.sv
   string                   instr_string_list[$];  // Queue of str
// riscv_instr_stream.sv
   riscv_instr              instr_list[$];         // Queue of riscv_instr
```

Inside riscv_instr_sequence.sv, the method `generate_instr_stream()` is responsible for turning the now-randomized main `instr_stream` object into lines of assembly language, and pushing them into the `instr_string_list[$]` queue. It iterates through the queue of `riscv_instr` objects, converting each one to a valid assembly statement, then pushes them into the queue of strings `instr_string_list`.
``` verilog
// google_riscv-dv/src/riscv_instr_sequence.sv:260
  virtual function void generate_instr_stream(bit no_label = 1'b0);
    // ...
    str = {prefix, instr_stream.instr_list[i].convert2asm()};
    instr_string_list.push_back(str);
  end
```

> N.B. `riscv_instr_sequence::instr_stream`[riscv_rand_instr_stream] is not the same as `riscv_asm_program_gen::instr_stream`[list[str]]. The overloaded terminology in RISCV-DV is IMO one of the most confusing things...

To populate the top-level `riscv_asm_program_gen.instr_stream[$]` queue of strings, we copy the queue items from each of the child riscv_sequence_item `instr_string_list[$]` fields. This happens in a few different locations within `riscv_asm_program_gen.sv`...
``` verilog
// google_riscv-dv/src/riscv_asm_program_gen.sv:118 - gen_program();
    `uvm_info(`gfn, "Generating main program instruction stream...done", UVM_LOW)
    instr_stream = {instr_stream, main_program[hart].instr_string_list};
// google_riscv-dv/src/riscv_asm_program_gen.sv:232 - gen_kernel_program()
    seq.generate_instr_stream();
    instr_stream = {instr_stream, seq.instr_string_list};
// google_riscv-dv/src/riscv_asm_program_gen.sv:306 - insert_sub_program()
    foreach(sub_program[i]) begin
      sub_program[i].post_process_instr();
      sub_program[i].generate_instr_stream();
      instr_stream = {instr_stream, sub_program[i].instr_string_list}; // list -> stream for clarity
    end
```


### Constructing the randomized streams of riscv_instr objects

The outline of this process is shown below for `riscv_asm_program_gen.main_program[NUM_HARTS]`.
``` verilog
// extract from : google_riscv-dv/src/riscv_asm_program_gen.sv::gen_program()
main_program[hart] = riscv_instr_sequence::type_id::create(get_label("main", hart)); // 1)
generate_directed_instr_stream();                                                    // 2)
`DV_CHECK_RANDOMIZE_FATAL(main_program[hart])                                        // 3)
main_program[hart].gen_instr();                                                      // 4)
main_program[hart].post_process_instr();                                             // 5)
main_program[hart].generate_instr_stream();                                          // 6)
instr_stream = {instr_stream, main_program[hart].instr_string_list};                 // 7)
```
Working backwards....

* 7\) `instr_stream = {instr_stream, main_program[hart].instr_string_list}`  
  This pushes the finalized list of assembly from main_program onto the top-level assembly object.

* 6\) `main_program[hart].generate_instr_stream()`  
  The fn `riscv_instr_sequence::generate_instr_stream()` comment reads : "// Convert the instruction stream to the string format". After we have generated a randomized riscv_instr_sequence object, its member riscv_instr_sequence.instr_stream contains the randomized stream of instruction objects for this sequence. We loop over them, calling (`instr_stream.instr_list[i].convert2asm()`) and adding any prefix labels to the line if it is needed.  
 ([See above...](#convert2asm---making-the-final-stringified-statements))

* 5\) `main_program[hart].post_process_instr()`  
  The first part of this function is :
  ``` verilog
  // google_riscv-dv/src/riscv_instr_sequence.sv:139 - post_process_instr()

  // Insert directed instructions, it's randomly mixed with the random instruction stream.
  foreach (directed_instr[i]) begin
    instr_stream.insert_instr_stream(directed_instr[i].instr_list);
  end
  ```
  The `riscv_instr_sequence` object has an array field `riscv_instr_stream directed_instr[]`, and each element `stream` object has a queue `riscv_instr instr_list[$]` of riscv_instr objects. The `riscv_instr_stream::insert_instr_stream()` function inserts the argument `new_instr[]`'s array of instructions into the stream object's queue, which in this case is the top-level stream `riscv_instr_sequence.instr_stream`. If called without the argument `idx`, the `insert_instr_stream()` function will randomly select an index within the the destination `isntr_list[$]` to insert the new queue of instruction.  
  Therefore, this call inserts the in-order stream of `riscv_instr` objects from each element of `directed_instr[]` at random locations into the sequence's `instr_stream.instr_list[$]` queue, growing the length of the overall queue to be the sum of all objects. The original queue of instructions in `riscv_instr_sequence.instr_stream.instr_list[$]` is now split up by various, shorter, directed queues of instructions.  

    Next in `main_program[hart].post_process_instr()`, we loop over all instructions and give them an index `idx`, while also inserting illegal or HINT instructions according to the percentages specificed.  
    Then we give all BRANCH instructions without targets a new local target. (Only jump forwards to avoid infinite-loops).

* 4\) `main_program[hart].gen_instr()`  
  This step goes on to call `instr_stream.gen_instr()`, and so-on down a tree, as described [here](#riscv_instr_base_testrun_phase).  
  It is only possible to call `gen_instr` on `riscv_rand_instr_stream` objects and those that derive from it. This method is not implemented for the base class `riscv_instr_stream`. (e.g. you can't call `gen_instr()` on a `riscv_instr_stream directed_instr[]` element. When that array is populated, whatever stream that was used to randomly created the directed stream is downcasted to a `riscv_instr_stream` object in `riscv_asm_program_gen::generate_directed_instr_stream()`).  

  The main stream of randomized instructions are not randomized by the top-level call `DV_CHECK_RANDOMIZE_FATAL(main_program[hart])`, the reason why is explained in the comment below.
  ``` verilog
  // google_riscv-dv/src/riscv_instr_sequence.sv:65
  
  // The main random instruction stream is generated by instr_stream.gen_instr(), which generates
  // each instruction one by one with a separate randomization call. It's not done by a single
  // randomization call for the entire instruction stream because this solution won't scale if
  // we have hundreds of thousands of instructions to generate. The constraint solver slows down
  // considerably as the instruction stream becomes longer. The downside is we cannot specify
  // constraints between instructions. The way to solve it is to have a dedicated directed
  // instruction stream for such scenarios, like hazard sequences.
    virtual function void gen_instr(bit is_main_program, bit no_branch = 1'b0);
  ```
  The `instr_stream.gen_instr()` is called in a loop, and within it each time `instr_stream::randomize_instr()` is called, which actually randomly selects the instruction, then performs the randomization of its fields.  
  First, `riscv_instr::get_rand_instr()` is called to get a valid instruction within the `cfg` and other constraints. Next, `riscv_instr_stream::randomize_gpr()` is called, which (unlike what it's name would suggest), randomizes any GPR's in the instruction (rd, rs1, rs2) and **ALSO** randomizes the csr and immediate of the instruction if they are present. (The call to `DV_CHECK_RANDOMIZE_WITH_FATAL` randomizes *ALL* rand/randc fields of the object subject to both the class constraints AND the inline constraints.)

* 3\) `DV_CHECK_RANDOMIZE_FATAL(main_program[hart])`  
  This randomizes all objects within the `riscv_instr_sequence` object `main_program`. (Note that this step does not actually create any randomized instructions. The directed_instr streams were randomized as part of step 2) (Within `riscv_asm_program_gen::generate_directed_instr_stream()`) and the main randomized instruction stream is generated randomly one instruction at a time as part of 4) ). 
  
* 2\) `generate_directed_instr_stream()`  
  This fn creates a new riscv_instr_stream for each registered directed instruction streams (either plusargs, or for this test), and randomizes them to create the queue of `riscv_instr` objects that satisfy the contrainsts. Directed instruction streams are randomized differently to the larger pool of randomized instructions within a test, the reason why is explained above in 4).  
  INSERT DESCRIPTION OF HOW THE RATIOS WORK HERE!!!!
  
* 1\) This just creates a sequence object, nothing to interesting about it.

### Final Instruction Counts

The +plusargs used to specify the program length are really only a minimum bound on the final length. The main randomized stream for a particular sequence object is populated with instructions using the `instr_cnt` field of the sequence , e.g. `main_program[hart].gen_instr()`. However, after this has occured, many other steps may stil add new instructions to the stream. Such as...
* riscv_asm_program_gen::gen_callstack()
* riscv_asm_program_gen::post_process_instr() [// Each directed instr stream adds more instructions](#asm_gengenerate_directed_instr_stream)  
This same principle occurs for all subprograms too, so the final assembly can be significantly longer than the cnt specified.


## Top-Down Program Flow

As part of building the testbench, we pass the 'riscv_dv_extension' directory as a +incdir, which allows the code in that directory to be `include`-ed into the build. This is how the riscv_core_settings.sv file is ingested, as it is included within 'riscv_instr_pkg.sv'. All of the variables within that file then become available to any module which imports the pkg.
This mechanism is how the following attributes are set...
  * XLEN, NUM_GPR, NUM_HARTS,
  * SATP_MODE(=BARE), supported_privileged_mode[],
  * unsupported_instr[], support_unaligned_load_store,
  * supported_isa[$], supported_interrupt_mode[$], max_interrupt_vector_num
  * support_pmp, support_epmp, support_debug_mode,
  * num_of_kernel_data_pages, kernel_data_page_size,
  * implemented_csr[], custom_csr[],
  * implemented_interrupt[], implemented_exception[]

### Building the RIG
```bash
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
### Running the RIG
``` bash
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
The `+UVM_TESTNAME` selects between different testnames in the test/ directory, of which the useful choices are...
  * riscv_instr_base_test
  * riscv_rand_instr_test

These tests are the entry-point into the RIG, and call the following build_phase() and run_phase() in the base_test.

### riscv_instr_base_test::build_phase()
```verilog
// google_riscv-dv/test/riscv_instr_base_test.sv
...
cfg = riscv_instr_gen_config::type_id::create("cfg");
`uvm_info(`gfn, "Create configuration instance...done", UVM_LOW)
...
```

This build_phase() constructs a riscv_instr_gen_config object *cfg*, which contain **most** (but not all) of the configuration knobs and parameters that drive and constrain the RIG. Upon creation (`create("cfg")` above), the uvm_cmdline_processor is used to pick up all the user +plusargs and then populate the class variables.
As well as the configuration knobs, the *riscv_instr_gen_config* object also contains rand fields which are populated with constraints based upon the plusarg-set variables. For each test, when `randomize_cfg()` is called in *run_phase()* below, we randomize the entire object to take a set of values, constrained to our +plusarg and riscv_core_setting.sv requirements.

### riscv_instr_base_test::run_phase()
```verilog
// google_riscv-dv/test/riscv_instr_base_test.sv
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
This run_phase() takes the *cfg* object, and uses it to do a few things.
  * First, the function `riscv_instr::create_instr_list(cfg)` is called, which takes a list of all the RISCV instructions the generator knows about, and filters out all of those which don't meet the `cfg` specified. It then creates lists of the valid instructions `riscv_instr::instr_category, riscv_instr::instr_group, riscv_instr::instr_names`.  
 These instruction lists are used to generate streams of instructions by calling down a tree, such as:
      * `riscv_asm_program_gen::gen_program()`
          * *`main_program[hart].gen_instr()`*
          * *`sub_program[i].gen_instr()`*
      * `riscv_instr_sequence::gen_instr()`  
           Create stream, add stack push/pull (preamble/prologue) streams if subprogram
      * `riscv_instr_stream::gen_instr()`  
           Create stream of required length (loop), disallow branch as last insn of stream.
      * `riscv_instr_stream::randomize_instr()`  
           Add possibility of ebreak in debug mode, exclude SP-relative insns if SP excluded, randomize GPR selection by operands
      * `riscv_instr::get_rand_instr()`  
           Get a single random instruction object, subject to the constraints of the fields setup in riscv_instr::create_instr_list(), and any additional constrains passed as include/exclude arguments to the function. This function is what accesses the valid instruction lists defined above : `riscv_instr::instr_category, riscv_instr::instr_group, riscv_instr::instr_names`.
      * ...to create a stream of [riscv_instr] objects.
  * We then create an `asm_gen` object, which represents the assembly of the random instructions we're about to generate. We call the method `get_directed_instr_stream()` followed by `apply_directed_instr()`, which populates the list of instructions we can randomly choose from with some further-constrained directed streams of instructions.
  * Finally we call `asm_gen.gen_program()`, which actually does what it says, now that we are setup.

#### asm_gen.gen_program()
<details>
  <summary>Click to show..</summary>

``` verilog
// google_riscv-dv/src/riscv_asm_program_gen.sv
instr_stream.delete();
// Generate program header
gen_program_header();
for (int hart = 0; hart < cfg.num_of_harts; hart++) begin
  string sub_program_name[$];
  instr_stream.push_back($sformatf("h%0d_start:", hart));
  if (!cfg.bare_program_mode) begin
    setup_misa();
    // Create all page tables
    create_page_table(hart);
    // Setup privileged mode registers and enter target privileged mode
    pre_enter_privileged_mode(hart);
  end
  // Init section
  gen_init_section(hart);
  // If PMP is supported, we want to generate the associated trap handlers and the test_done
  // section at the start of the program so we can allow access through the pmpcfg0 CSR
  if (riscv_instr_pkg::support_pmp && !cfg.bare_program_mode) begin
    gen_trap_handlers(hart);
    // Ecall handler
    gen_ecall_handler(hart);
    // Instruction fault handler
    gen_instr_fault_handler(hart);
    // Load fault handler
    gen_load_fault_handler(hart);
    // Store fault handler
    gen_store_fault_handler(hart);
    if (hart == 0) begin
      gen_test_done();
    end
  end
  // Generate sub program
  gen_sub_program(hart, sub_program[hart], sub_program_name, cfg.num_of_sub_program);
  // Generate main program
  main_program[hart] = riscv_instr_sequence::type_id::create(get_label("main", hart));
  main_program[hart].instr_cnt = cfg.main_program_instr_cnt;
  main_program[hart].is_debug_program = 0;
  main_program[hart].label_name = main_program[hart].get_name();
  generate_directed_instr_stream(.hart(hart),
                                 .label(main_program[hart].label_name),
                                 .original_instr_cnt(main_program[hart].instr_cnt),
                                 .min_insert_cnt(1),
                                 .instr_stream(main_program[hart].directed_instr));
  main_program[hart].cfg = cfg;
  `DV_CHECK_RANDOMIZE_FATAL(main_program[hart])
  main_program[hart].gen_instr(.is_main_program(1), .no_branch(cfg.no_branch_jump));
  // Setup jump instruction among main program and sub programs
  gen_callstack(main_program[hart], sub_program[hart], sub_program_name,
                cfg.num_of_sub_program);
  `uvm_info(`gfn, "Generating callstack...done", UVM_LOW)
  main_program[hart].post_process_instr();
  `uvm_info(`gfn, "Post-processing main program...done", UVM_LOW)
  main_program[hart].generate_instr_stream();
  `uvm_info(`gfn, "Generating main program instruction stream...done", UVM_LOW)
  instr_stream = {instr_stream, main_program[hart].instr_string_list};
  // If PMP is supported, need to jump from end of main program to test_done section at the end
  // of main_program, as the test_done will have moved to the beginning of the program
  instr_stream = {instr_stream,
                  $sformatf("%sla x%0d, test_done", indent, cfg.scratch_reg),
                  $sformatf("%sjalr x0, x%0d, 0", indent, cfg.scratch_reg)
                 };
  // Test done section
  // If PMP isn't supported, generate this in the normal location
  if (hart == 0 & !riscv_instr_pkg::support_pmp) begin
    gen_test_done();
  end
  // Shuffle the sub programs and insert to the instruction stream
  insert_sub_program(sub_program[hart], instr_stream);
  `uvm_info(`gfn, "Inserting sub-programs...done", UVM_LOW)
  `uvm_info(`gfn, "Main/sub program generation...done", UVM_LOW)
  // Program end
  gen_program_end(hart);
  if (!cfg.bare_program_mode) begin
    // Generate debug rom section
    if (riscv_instr_pkg::support_debug_mode) begin
      gen_debug_rom(hart);
    end
  end
  gen_section({hart_prefix(hart), "instr_end"}, {"nop"});
end
for (int hart = 0; hart < cfg.num_of_harts; hart++) begin
  // Starting point of data section
  gen_data_page_begin(hart);
  if(!cfg.no_data_page) begin
    // User data section
    gen_data_page(hart);
    // AMO memory region
    if ((hart == 0) && (RV32A inside {supported_isa})) begin
      gen_data_page(hart, .amo(1));
    end
  end
  // Stack section
  gen_stack_section(hart);
  if (!cfg.bare_program_mode) begin
    // Generate kernel program/data/stack section
    gen_kernel_sections(hart);
  end
  // Page table
  if (!cfg.bare_program_mode) begin
    gen_page_table_section(hart);
  end
end
```

</details>

## Directed Instruction Streams

Within `riscv_instr_base_test::run_phase()`, after creating the asm_gen object with our randomized config, we call the functions `asm_gen.get_directed_instr_stream` followed by `apply_directed_instr()`.
The function `asm_gen.get_directed_instr_stream()` checks for plusargs specifying directed streams to be used in the test, [as specified here](https://htmlpreview.github.io/?https://github.com/google/riscv-dv/blob/master/docs/build/singlehtml/index.html#document-configuration). For each valid plusarg found, `asm_gen.add_directed_instr_stream()` is called to add them to a class-variable list as `asm_gen.directed_instr_stream_ratio[name] = ratio`.
Then, `apply_directed_instr()` is a per-test function to add any more directed instruction streams to the asm_gen variable. For example, the test `riscv_rand_instr_test` has directed instr as shown in the following block.
After this, the directed instructions are configured, and are not generated until `asm_gen.generate_directed_instr_stream()` is called.

### google_riscv-dv/test/riscv_instr_test_lib.sv:31
``` verilog
virtual function void apply_directed_instr();
  // Mix below directed instruction streams with the random instructions
  asm_gen.add_directed_instr_stream("riscv_load_store_rand_instr_stream", 4);
  asm_gen.add_directed_instr_stream("riscv_loop_instr", 3);
  asm_gen.add_directed_instr_stream("riscv_jal_instr", 4);
  asm_gen.add_directed_instr_stream("riscv_hazard_instr_stream", 4);
  asm_gen.add_directed_instr_stream("riscv_load_store_hazard_instr_stream", 4);
  asm_gen.add_directed_instr_stream("riscv_multi_page_load_store_instr_stream", 4);
  asm_gen.add_directed_instr_stream("riscv_mem_region_stress_test", 4);
endfunction
```

#### asm_gen.generate_directed_instr_stream

The `riscv_instr_gen_config` object has the following control-knobs for controlling instruction count.
``` verilog
  int stack_len = 5000;
  int kernel_stack_len = 4000;
  int kernel_program_instr_cnt = 400;
  int instr_cnt = 200;
```
.. as well as the following options controlling directed instruction stream ratios and frequency..

``` verilog
  bit                    no_directed_instr;
  int                    illegal_instr_ratio;
  int                    hint_instr_ratio;
  rand int               single_step_iterations;
  int                    max_directed_instr_stream_seq = 20;
```
And while specifying directed_instr_streams as plusargs to the test, we also have a ratio knob to control them...

``` verilog
// Extract from riscv-dv documentation

//+directed_instr_n=instr_sequence_name,frequency(number of insertions per 1000 instructions)
+directed_instr_5=riscv_multi_page_load_store_instr_stream,4

// An alternative command line options for directed instruction stream
+stream_name_0=riscv_multi_page_load_store_instr_stream
+stream_freq_0=4
```

The logic for how many directed_instruction streams is confusing.
If within `testlist.yaml` the following +plusargs were specified...
``` verilog
+instr_cnt=10000
+num_of_sub_program=5
+directed_instr_0=riscv_load_store_rand_instr_stream,40
```
Firstly this turns into 6 seperate programs (1 main + 5 sub), each of which independently has the directed_streams added to.
The +instr_cnt is used when randomizing the total length of the 6 programs, but then the 40/1000 pct of the directed stream is calculated against each individual program. Eg.
``` bash
UVM_INFO test/riscv_instr_base_test.sv(106) @ 0: uvm_test_top [uvm_test_top] riscv_instr_gen_config is randomized:
---------------------------------------------------------------------------
Name                               Type                    Size  Value
---------------------------------------------------------------------------
cfg                                riscv_instr_gen_config  -     @4309
  main_program_instr_cnt           integral                32    'd4949       // 4949 * (40/1000) = 197
  sub_program_instr_cnt            sa(integral)            5     -
    [0]                            integral                32    'd75         //   75 * (40/1000) =   3
    [1]                            integral                32    'd131        //  131 * (40/1000) =   5
    [2]                            integral                32    'd443        //  443 * (40/1000) =  17
    [3]                            integral                32    'd496        //  496 * (40/1000) =  19
    [4]                            integral                32    'd3906       // 3906 * (40/1000) = 156
                                                                 ------                             ---
                                                                 d10000                             397
```
This result actually represents the fact that 397 seperately-randomized directed instruction streams are going to be inserted across all 6 programs.
If within `testlist.yaml` the following +plusargs were specified...
``` verilog
+instr_cnt=10000
+num_of_sub_program=5
+directed_instr_0=riscv_load_store_rand_instr_stream,40
+directed_instr_1=riscv_load_store_hazard_instr_stream,40
+directed_instr_2=riscv_multi_page_load_store_instr_stream,40
+directed_instr_3=riscv_load_store_rand_addr_instr_stream,40
```
Then across the 6 programs ...
``` bash
UVM_INFO test/riscv_instr_base_test.sv(106) @ 0: uvm_test_top [uvm_test_top] riscv_instr_gen_config is randomized:

---------------------------------------------------------------------------
Name                               Type                    Size  Value
---------------------------------------------------------------------------
cfg                                riscv_instr_gen_config  -     @4309
  main_program_instr_cnt           integral                32    'd4949       // 4949 * (40/1000) = 197 * 4 =  788
  sub_program_instr_cnt            sa(integral)            5     -
    [0]                            integral                32    'd75         //   75 * (40/1000) =   3 * 4 =   12
    [1]                            integral                32    'd131        //  131 * (40/1000) =   5 * 4 =   20
    [2]                            integral                32    'd443        //  443 * (40/1000) =  17 * 4 =   68
    [3]                            integral                32    'd496        //  496 * (40/1000) =  19 * 4 =   76
    [4]                            integral                32    'd3906       // 3906 * (40/1000) = 156 * 4 =  624
                                                                 ------                             ---       ----
                                                                 d10000                             397       1588
```
We can now see that the total number of independently-randomized directed instruction streams inserted would be 1588.  
Depending on the length each stream is randomized to, this can easily balloon the final combined program size to be much larger than the +instr_cnt would originally indicate.

Eg. the directed instruction classes in the example each randomize to a stream of the following lengths...
``` verilog
// google_riscv-dv/src/riscv_load_store_instr_lib.sv:257
class riscv_load_store_rand_instr_stream extends riscv_load_store_base_instr_stream;
  constraint legal_c {
    num_load_store inside {[10:30]};
    num_mixed_instr inside {[10:30]};
  }
// Avg 20 load/store instr + 20 random mixed-in instr == 40
// * 397 == 15880

// google_riscv-dv/src/riscv_load_store_instr_lib.sv:291
class riscv_load_store_hazard_instr_stream extends riscv_load_store_base_instr_stream;
  constraint legal_c {
    num_load_store inside {[10:20]};
    num_mixed_instr inside {[1:7]};
  }
// Avg 15 load/store instr + 4 mixed-in instr == 19
// * 397 == 7542

// google_riscv-dv/src/riscv_load_store_instr_lib.sv:341
class riscv_multi_page_load_store_instr_stream extends riscv_mem_access_stream;

  constraint reasonable_c {
    num_of_instr_stream inside {[2:8]};
  }

  foreach(stream[i]) begin
    stream[i].min_instr_cnt = 5;
    stream[i].max_instr_cnt = 10;
// Avg 5 stream, with 7 instr per stream == 35
// * 397 == 13895

// google_riscv-dv/src/riscv_load_store_instr_lib.sv:428
class riscv_load_store_rand_addr_instr_stream extends riscv_load_store_base_instr_stream;

  constraint legal_c {
    num_load_store inside {[5:10]};
    num_mixed_instr inside {[5:10]};
  }
// Avg 7 load/store instr + 7 mixed-in instr = 14 instr
// * 397 == 5558
```
Therefore, a total of (15880 + 7542 + 13895 + 5558) == 42875 instructions are added.
+10000 instr_cnt == 52875 (on average, each stream is randomized so this is the mean.)

### classref

* riscv_instr_stream
    * riscv_rand_instr_stream
        * riscv_loop_instr
        * riscv_directed_instr_stream
            * riscv_mem_access_stream
                * riscv_load_store_base_instr_stream
                    * riscv_single_load_store_instr_stream 
                    * riscv_load_store_stress_instr_stream
                        * riscv_load_store_shared_mem_stream 
                    * riscv_load_store_rand_instr_stream 
                    * riscv_hazard_instr_stream
                    * riscv_load_store_hazard_instr_stream
                    * riscv_load_store_rand_addr_instr_stream
                * riscv_vector_load_store_instr_stream
                    * riscv_vector_amo_instr_stream
                * riscv_amo_base_instr_stream
                    * riscv_lr_sc_instr_stream
                    * riscv_amo_instr_stream
                    * 
            * riscv_multi_page_load_store_instr_stream
                * riscv_mem_region_stress_test 
            * riscv_jump_instr
        * riscv_jal_instr
        * riscv_push_stack_instr
        * riscv_pop_stack_instr
        * riscv_int_numeric_corner_stream
        * 

## Main Class Variables / Classref 

#### riscv_asm_program_gen.sv
``` verilog
//-----------------------------------------------------------------------------------------
// RISC-V assembly program generator
//
// This is the main class to generate a complete RISC-V program, including the init routine,
// instruction section, data section, stack section, page table, interrupt and exception
// handling etc. Check gen_program() function to see how the program is generated.
//-----------------------------------------------------------------------------------------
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
```

#### riscv_instr_sequence.sv
``` verilog
//-----------------------------------------------------------------------------------------
// RISC-V instruction sequence
//
// This class is used to generate a single instruction sequence for a RISC-V assembly program.
// It's used by riscv_asm_program_gen to generate the main program and all sub-programs. The
// flow is explained below:
// For main program:
// - Generate instruction sequence body.
// - Post-process the load/store/branch instructions.
// - Insert the jump instructions to its sub-programs (done by riscv_asm_program_gen).
// For sub program:
// - Generate the stack push instructions which are executed when entering this program.
// - Generate instruction sequence body.
// - Generate the stack pop instructions which are executed before exiting this program.
// - Post-process the load/store/branch instructions.
// - Insert the jump instructions to its sub-programs (done by riscv_asm_program_gen).
// - Generate a return instruction at the end of the program.
//-----------------------------------------------------------------------------------------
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
```

#### riscv_instr_stream.sv
``` verilog
// Base class for RISC-V instruction stream
// A instruction stream here is a queue of RISC-V basic instructions.
// This class also provides some functions to manipulate the instruction stream, such as:
// - inserting a new instruction
// - mix two instruction streams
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
```
