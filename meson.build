project('singularity-phone', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-phone"', language: 'c')
subdir('po')

foundation_binary = get_option('foundation_binary')

if get_option('legacy_vala')
  add_languages('vala', native: false)

  gtk_dep  = dependency('sit-1')
  gee_dep  = dependency('gee-0.8')
  gio_dep  = dependency('gio-2.0')
  json_dep = dependency('json-glib-1.0')

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )
  system_dep = dependency('singularity-system-1.0',
    fallback: ['libsingularity', 'libsingularity_system_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  if system_dep.type_name() == 'internal'
    system_vapi_dir = join_paths(meson.current_source_dir(), 'subprojects', 'libsingularity', 'src', 'vapi')
    add_project_arguments(['--vapidir=' + system_vapi_dir], language: 'vala')
  endif

  deps = [gtk_dep, gee_dep, gio_dep, json_dep, libsingularity_dep, system_dep]

  core = files(
    'legacy/src/call_log.vala',
  )

  executable('singularity-phone',
    core + files(
      'legacy/src/keypad.vala',
      'legacy/src/window.vala',
      'legacy/src/app.vala',
      'legacy/src/hub_bridge.vala',
      'legacy/src/agent_intents.vala',
    ),
    dependencies: deps,
    install: true
  )

  voice_test = executable('voice-test', core + files('legacy/tests/voice_test.vala'), dependencies: deps)
  test('voice', voice_test, env: ['PHONE_TEST_DIR=' + meson.current_build_dir()])
elif foundation_binary == ''
  foundationc = find_program('foundationc')
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-phone', check: true)
  custom_target('singularity-phone',
    output: 'singularity-phone',
    command: [foundationc, 'build', meson.current_source_dir() / 'singularity-phone',
              '--backend', 'llvm', '-o', '@OUTPUT@'],
    build_always_stale: true,
    build_by_default: true,
    install: true,
    install_dir: get_option('bindir')
  )
else
  install_data(foundation_binary,
    rename: 'singularity-phone',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('bindir')
  )
endif

service_conf = configuration_data()
service_conf.set('bindir', get_option('prefix') / get_option('bindir'))
configure_file(
  input: 'data/dev.sinty.phone.service.in',
  output: 'dev.sinty.phone.service',
  configuration: service_conf,
  install: true,
  install_dir: get_option('datadir') / 'dbus-1' / 'services'
)

install_data('data/dev.sinty.phone.desktop',
  install_dir: get_option('datadir') / 'applications'
)

install_data('data/icons/dev.sinty.phone.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.phone.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
      'data/icons/iride/layers/002.svg',
      'data/icons/iride/layers/003.svg',
      'data/icons/iride/layers/004.svg',
      'data/icons/iride/layers/005.svg',
      'data/icons/iride/layers/006.svg',
      'data/icons/iride/layers/007.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

install_data('data/icons/dev.sinty.phone-keypad-symbolic.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'symbolic' / 'apps'
)

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)
