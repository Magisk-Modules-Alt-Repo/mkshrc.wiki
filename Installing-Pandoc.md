```shell
#!/system/bin/sh
source $MKLIB/console/ui_print.sh
source $MKLIB/console/abort.sh
source $MKLIB/util/setperm.sh

version="2.19.2"
url="https://github.com/jgm/pandoc/releases/download/$version/pandoc-$version-linux-arm64.tar.gz"

tarball_tmp=$(mktemp -u pandoc.tar.gz.XXXXXXXXXX)
if curl -X GET --fail -L -o "$tarball_tmp" "$url"; then
  ui_print cyan "Extracting..."
  # All this dance is because `tar --strip=1` does not work everywhere
  temp=$(mktemp -dt pandoc.XXXXXXXXXX)
  if [ -d "$temp" ]; then
    tar xfz $tarball_tmp -C "$temp"
    ui_print cyan "> Install pandoc to $PREFIX/bin"
    install "$temp/pandoc-$version/bin/pandoc" $PREFIX/bin/pandoc
    ui_print cyan "> Link pandoc with pandoc-server"
    ln -s "$PREFIX/bin/pandoc" $PREFIX/bin/pandoc-server
    ui_print green "Setting permission for pandoc"
    setperm $PREFIX/bin/pandoc $USER $USER 0755
    ui_print yellow "> Remove temp files"
    rm -rf "$temp"
    rm $tarball_tmp*
  else
    abort 404 "> $temp was not found!"
  fi
else
  abort 500 "> Failed to download $url."
fi

unset tarball_tmp temp url version
```