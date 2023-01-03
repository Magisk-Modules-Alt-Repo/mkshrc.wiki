Requirement is the latest version of this module

> Any user will be able to run this script

```shell
#!/system/bin/sh

source $MKLIB/console/ui_print.sh
source $MKLIB/console/abort.sh
source $MKLIB/util/grepprop.sh
source $MKLIB/util/sudo.sh

function main {
  function printHelp {
    echo ""
    echo "Usage: mkshrc-mm [options]"
    echo "\tlist   \tList all installed modules"
    exit 1 # Exit script after printing help
  }

  function list {
    local magisk=$(sudo magisk --path)
    local modules=$magisk/.magisk/modules

    for module in $(sudo ls $modules); do
      function get {
        ui_print "$1" "$(grepprop:insecure $2 $modules/$module/module.prop)"
      }
      ui_print none "=================================="
      ui_print none "Name: $(get green name)"
      ui_print none "Version: $(get cyan version)"
      ui_print none "Version code: $(get red versionCode)"
      if [ -f "$modules/$module/service.sh" ]; then
        ui_print none "Has service: $(ui_print yellow "true")"
      fi
      if [ -f "$modules/$module/post-fs-data.sh" ]; then
        ui_print none "Has post-fs-data: $(ui_print yellow "true")"
      fi
    done
  }

  while [ "${1:-}" != "" ]; do
    case "$1" in
    "list")
      list $2
      ;;
    "help")
      printHelp
      ;;
    esac
    shift
  done
}

main $@
```