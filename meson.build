project('pkcs11-json')

castxml = find_program('castxml', required: false)
if castxml.found()
  # Run gen.py with a Python 3 interpreter found by meson rather than
  # relying on the script's shebang, which may resolve to Python 2.
  python = import('python').find_installation('python3')
  pkcs11_json_gen = generator(
    python,
    output: '@BASENAME@.json',
    arguments: [
      meson.current_source_dir() / 'gen.py', '@INPUT@', '--outfile', '@OUTPUT@',
      '--castxml-program', castxml.path(),
    ],
  )
else
  pkcs11_json_gen = generator(
    find_program('cp'),
    output: '@BASENAME@.json',
    arguments: [
      meson.project_source_root() / 'generated' / 'pkcs11.json', '@OUTPUT@',
    ],
  )
endif
