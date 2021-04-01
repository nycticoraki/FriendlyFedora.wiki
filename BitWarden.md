https://fedora.pkgs.org/33/fedora-aarch64/  
https://docs.fedoraproject.org/en-US/packaging-guidelines/Node.js/#_bundling_script  
https://src.fedoraproject.org/rpms/nodejs-packaging/

#### Dependencies:
https://github.com/bitwarden/cli/blob/master/package.json#L76-L93

#### Steps to Create a Package/Local Repository:
1. nodejs-packaging-bundler @bitwarden/cli #generate tar file
2. spec file #manual creation
```
%global npm_name @bitwarden/cli

Name:           nodejs-%{npm_name}
Version:        1.15.1
Release:        1%{?dist}
Summary:        The Bitwarden CLI is a powerful, full-featured command-line interface (CLI) tool to access and manage a Bitwarden vault. The CLI is written with TypeScript and Node.js and can be run on Windows, macOS, and Linux distributions.

License:        GPL-3.0
URL:            https://github.com/bitwarden/cli
Source0:        http://registry.npmjs.org/%{npm_name}/-/%{npm_name}-%{version}.tgz
Source1:        %{npm_name}-%{version}-nm-prod.tgz
Source2:        %{npm_name}-%{version}-nm-dev.tgz
Source3:        %{npm_name}-%{version}-bundled-licenses.txt

BuildArch:      noarch
ExclusiveArch:  %{nodejs_arches} noarch

Requires:       nodejs
BuildRequires:  nodejs-devel

%description
%{summary}.


%prep
%setup -q -n package
cp %{SOURCE3} .
# Setup bundled runtime(prod) node modules
tar xfz %{SOURCE1}
mkdir -p node_modules
pushd node_modules
ln -s ../node_modules_prod/* .
ln -s ../node_modules_prod/.bin .
popd

%build
#nothing to do

%install
mkdir -p %{buildroot}%{nodejs_sitelib}/%{npm_name}
cp -pr package.json index.js lib/ \
    %{buildroot}%{nodejs_sitelib}/%{npm_name}
# Copy over bundled nodejs modules
cp -pr node_modules node_modules_prod \
    %{buildroot}%{nodejs_sitelib}/%{npm_name}

mkdir -p %{buildroot}%{nodejs_sitelib}/bitwarden/bin
install -p -D -m0755 bin/bitwarden %{buildroot}%{nodejs_sitelib}/bitwarden/bin/bitwarden
mkdir -p %{buildroot}%{_bindir}
ln -sf %{nodejs_sitelib}/bitwarden/bin/bitwarden %{buildroot}%{_bindir}/bitwarden

%check
%{__nodejs} -e 'require("./")'
# Setup bundled dev node_modules for testing
#   Note: this cannot be in %%prep or the dev node_modules
#            can get pulled into the regular rpm
tar xfz %{SOURCE2}
pushd node_modules
ln -s ../node_modules_dev/* .
popd
pushd node_modules/.bin
ln -s ../../node_modules_dev/.bin/* .
popd
# Run tests
./node_modules/.bin/tap test/*.js


%files
%doc readme.markdown
%license LICENSE %{npm_name}-%{version}-bundled-licenses.txt
%{nodejs_sitelib}/bitwarden
%{_bindir}/bitwarden


%changelog
# Thur 4-1-2021 Friendly Fedora Team init spec
```
3. fedpkg --release rawhide srpm 
4. rpmbuild --rebuild 


#### Working on:

```
Gerry:
++ "node-fetch": "2.2.0"
++ "node-forge": "0.7.6"

Mike:
++ "jsdom": "13.2.0"
  ++ acorn-globals
     ++ acorn-walk
  ++ cssom
     ++ cssstyle
  ++ data-urls
  ++ decimal.js
  ++ domexception
  ++ escodegen
  ++ html-encoding-sniffer
  ++ is-potential-custom-element-name
  ++ nwsapi
  ++ parse5
  ++ request
     ++ aws-sign 
     ++ aws4
     ++ caseless
     ++ combined-stream
     ++ extend
     ++ forever-agent
     ++ form-data
     ++ har-validator
     ++ http-signature
     ++ is-typedarray
     ++ isstream
     ++ json-stringify-safe
     ++ mime-types
     ++ oauth-sign
     ++ performance-now
     ++ qs
     ++ safe-buffer
     ++ tunnel-agent
     ++ uuid
  ++ request-promise-native
     ++ request-promise-core
     ++ stealthy-require
  ++ saxes
     ++ xmlchars
  ++ symbol-tree
  ++ tough-cookie
    ++ psl
    ++ universalify
  ++ w3c-hr-time
    ++ browser-process-hrtime
  ++ w3c-xmlseralizer
    ++ xml-name-validator
  ++ webidl-conversions
  ++ whatwg-encoding
    ++ iconv-lite
      ++ safer-buffer
  ++ whatwg-mimetype
  ++ whatwg-url
    ++ lodash
    ++ tr46
    ++ webidl-conversions
  ++ xml-name-validator
  ++ abab

Manny:
++ "browser-hrtime": "^1.1.8"
++ "https-proxy-agent": "5.0.0"
  ++ agent-base
  ++ debug
     ++ms

Jaki:
++ "lunr": "2.3.3"
++ "tldjs": "2.3.1"
  ++ punycode

Joe:
++ "inquirer": "6.2.0"
  ++ "ansi-escapes"
    ++ "type-fest"
  ++ "chalk"
    ++ "ansi-styles"
    ++ "supports-color"
  ++ "cli-cursor"
    ++ "restore-cursor"
      ++ "onetime"
        ++ "mimic-fn"
      ++ "signal-exit"
  ++ "cli-width"
  ++ "external-editor"
    ++ "chardet"
    ++ "iconv-lite"
      ++ "safer-buffer"
    ++ "tmp"
      ++ "rimraf"
        ++ "glob"
          ++ "fs.realpath"
          ++ "inflight"
          ++ "inherits"
          ++ "minimatch"
            ++ "brace-expansion"
              ++ "balanced-match"
          ++ "once"
            ++ "wrappy"
          ++ "path-is-absolute"
  ++ "figures"
    ++ "escape-string-regexp"
  ++ "lodash"
  ++ "mute-stream"
  ++ "run-async"
  ++ "rxjs"
    ++ "tslib"
  ++ "string-width"
    ++ "emoji-regex"
    ++ "is-fullwidth-code-point"
  ++ "strip-ansi"
    ++ "ansi-regex"
  ++ "through"
++ "lowdb": "1.0.0"
  ++ "graceful-fs"
  ++ "is-promise"
  ++ "lodash"
  ++ "pify"
  ++ "steno"
```

#### Packaged (us)
```
"big-integer": "1.6.36" (gerry)
"zxcvbn": "4.4.2" (gerry)
```

#### Already Packaged (other):
```
"chalk": "2.4.1",
"commander": "7.0.0",
"papaparse": "4.6.0",
"form-data": "2.3.2",
"open": "7.1.0"
```