## 必要なパッケージのインストール

```
brew tap petere/sgml
```


```
brew install docbook docbook-dsssl docbook-sgml docbook-xsl openjade
```

```
brew install docbook docbook-dsssl docbook-sgml docbook-xsl openjade
==> Downloading https://homebrew.bintray.com/bottles/docbook-5.1_1.catalina.bott
==> Downloading from https://akamai.bintray.com/81/8152e5356c47a7b8282f3ed84ee3f
######################################################################## 100.0%
==> Pouring docbook-5.1_1.catalina.bottle.tar.gz
==> xmlcatalog --noout --create /usr/local/etc/xml/catalog
==> xmlcatalog --noout --del file:///usr/local/opt/docbook/docbook/xml/4.2/catal
==> xmlcatalog --noout --add nextCatalog  file:///usr/local/opt/docbook/docbook/
==> xmlcatalog --noout --del file:///usr/local/opt/docbook/docbook/xml/4.1.2/cat
==> xmlcatalog --noout --add nextCatalog  file:///usr/local/opt/docbook/docbook/
==> xmlcatalog --noout --del file:///usr/local/opt/docbook/docbook/xml/4.3/catal
==> xmlcatalog --noout --add nextCatalog  file:///usr/local/opt/docbook/docbook/
==> xmlcatalog --noout --del file:///usr/local/opt/docbook/docbook/xml/4.4/catal
==> xmlcatalog --noout --add nextCatalog  file:///usr/local/opt/docbook/docbook/
==> xmlcatalog --noout --del file:///usr/local/opt/docbook/docbook/xml/4.5/catal
==> xmlcatalog --noout --add nextCatalog  file:///usr/local/opt/docbook/docbook/
==> xmlcatalog --noout --del file:///usr/local/opt/docbook/docbook/xml/5.0/catal
==> xmlcatalog --noout --add nextCatalog  file:///usr/local/opt/docbook/docbook/
==> xmlcatalog --noout --del file:///usr/local/opt/docbook/docbook/xml/5.1/catal
==> xmlcatalog --noout --add nextCatalog  file:///usr/local/opt/docbook/docbook/
==> Caveats
To use the DocBook package in your XML toolchain,
you need to add the following to your ~/.bashrc:

export XML_CATALOG_FILES="/usr/local/etc/xml/catalog"
==> Summary
🍺  /usr/local/Cellar/docbook/5.1_1: 199 files, 8.9MB
==> Installing docbook-dsssl from petere/sgml
==> Downloading https://github.com/petere/homebrew-sgml/releases/download/bottle
==> Downloading from https://github-production-release-asset-2e65be.s3.amazonaws
######################################################################## 100.0%
==> Pouring docbook-dsssl-1.79.yosemite.bottle.tar.gz
==> xmlcatalog --sgml --noout --no-super-update --add /usr/local/etc/sgml/catalo
🍺  /usr/local/Cellar/docbook-dsssl/1.79: 259 files, 2.4MB
==> Installing docbook-sgml from petere/sgml
==> Downloading https://github.com/petere/homebrew-sgml/releases/download/bottle
==> Downloading from https://github-production-release-asset-2e65be.s3.amazonaws
######################################################################## 100.0%
==> Pouring docbook-sgml-4.2.yosemite.bottle.tar.gz
==> xmlcatalog --sgml --noout --no-super-update --add /usr/local/etc/sgml/catalo
Error: undefined method `undent' for #<String:0x00007f97834153d0>
Please report this issue:
  https://docs.brew.sh/Troubleshooting
/usr/local/Homebrew/Library/Taps/petere/homebrew-sgml/docbook-sgml.rb:40:in `caveats'
/usr/local/Homebrew/Library/Homebrew/caveats.rb:19:in `caveats'
/System/Library/Frameworks/Ruby.framework/Versions/2.6/usr/lib/ruby/2.6.0/forwardable.rb:224:in `empty?'
/usr/local/Homebrew/Library/Homebrew/formula_installer.rb:650:in `caveats'
/usr/local/Homebrew/Library/Homebrew/formula_installer.rb:699:in `finish'
/usr/local/Homebrew/Library/Homebrew/cmd/install.rb:331:in `install_formula'
/usr/local/Homebrew/Library/Homebrew/cmd/install.rb:261:in `block in install'
/usr/local/Homebrew/Library/Homebrew/cmd/install.rb:259:in `each'
/usr/local/Homebrew/Library/Homebrew/cmd/install.rb:259:in `install'
/usr/local/Homebrew/Library/Homebrew/brew.rb:110:in `<main>'
```



メッセージが表示されない
インストールはできている
.undentを削除する
```
  def caveats; <<-EOS.undent
    To use the DocBook SGML package in your SGML toolchain,
    you need to add the following to your ~/.bashrc:

    export SGML_CATALOG_FILES="#{etc}/sgml/catalog"
    EOS
  end
```



## configure

```
LDFLAGS="-L/usr/local/opt/gettext/lib" CPPFLAGS="-I/usr/local/opt/gettext/include" ./configure --enable-nls --with-libxml --with-libxslt 
```


