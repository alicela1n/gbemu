project('gbemu', 'c',
  version : '0.1',
  default_options : ['warning_level=3'])

executable('gbemu',
           'src/main.c',
           'src/cpu.c',
           'src/cpu_instr.c',
           'src/ppu.c',
           'src/rom.c',
           'src/memory.c',
           'src/linkport.c',
           'src/interrupts.c',
           'src/log.c',
           install : true)

test_add = executable('test_add',
                  'src/tests/test_add.c',
                  'src/cpu.c',
                  'src/cpu_instr.c',
                  'src/ppu.c',
                  'src/rom.c',
                  'src/memory.c',
                  'src/linkport.c',
                  'src/interrupts.c',
                  'src/log.c',
                  'src/tests/unity.c')

test_adc = executable('test_adc',
                  'src/tests/test_adc.c',
                  'src/cpu.c',
                  'src/cpu_instr.c',
                  'src/ppu.c',
                  'src/rom.c',
                  'src/memory.c',
                  'src/linkport.c',
                  'src/interrupts.c',
                  'src/log.c',
                  'src/tests/unity.c')

test_add16 = executable('test_add16',
                  'src/tests/test_add16.c',
                  'src/cpu.c',
                  'src/cpu_instr.c',
                  'src/ppu.c',
                  'src/rom.c',
                  'src/memory.c',
                  'src/linkport.c',
                  'src/interrupts.c',
                  'src/log.c',
                  'src/tests/unity.c')

test_sub = executable('test_sub',
                  'src/tests/test_sub.c',
                  'src/cpu.c',
                  'src/cpu_instr.c',
                  'src/ppu.c',
                  'src/rom.c',
                  'src/memory.c',
                  'src/linkport.c',
                  'src/interrupts.c',
                  'src/log.c',
                  'src/tests/unity.c')

test_sbc = executable('test_sbc',
                  'src/tests/test_sbc.c',
                  'src/cpu.c',
                  'src/cpu_instr.c',
                  'src/ppu.c',
                  'src/rom.c',
                  'src/memory.c',
                  'src/linkport.c',
                  'src/interrupts.c',
                  'src/log.c',
                  'src/tests/unity.c')

test_ld = executable('test_ld',
                  'src/tests/test_ld.c',
                  'src/cpu.c',
                  'src/cpu_instr.c',
                  'src/ppu.c',
                  'src/rom.c',
                  'src/memory.c',
                  'src/linkport.c',
                  'src/interrupts.c',
                  'src/log.c',
                  'src/tests/unity.c')

test_jp = executable('test_jp',
                  'src/tests/test_jp.c',
                  'src/cpu.c',
                  'src/cpu_instr.c',
                  'src/ppu.c',
                  'src/rom.c',
                  'src/memory.c',
                  'src/linkport.c',
                  'src/interrupts.c',
                  'src/log.c',
                  'src/tests/unity.c')

test_memory = executable('test_memory',
                  'src/tests/test_memory.c',
                  'src/cpu.c',
                  'src/cpu_instr.c',
                  'src/ppu.c',
                  'src/rom.c',
                  'src/memory.c',
                  'src/linkport.c',
                  'src/interrupts.c',
                  'src/log.c',
                  'src/tests/unity.c')

test_flags = executable('test_flags',
                  'src/tests/test_flags.c',
                  'src/cpu.c',
                  'src/cpu_instr.c',
                  'src/ppu.c',
                  'src/rom.c',
                  'src/memory.c',
                  'src/linkport.c',
                  'src/interrupts.c',
                  'src/log.c',
                  'src/tests/unity.c')

test('test_add', test_add)
test('test_add16', test_add16)
test('test_adc', test_adc)
test('test_sub', test_sub)
test('test_sbc', test_sbc)
test('test_ld', test_ld)
test('test_jp', test_jp)
test('test_memory', test_memory)
test('test_flags', test_flags)
