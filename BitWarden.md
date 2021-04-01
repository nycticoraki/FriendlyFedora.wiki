https://fedora.pkgs.org/33/fedora-aarch64/  
https://docs.fedoraproject.org/en-US/packaging-guidelines/Node.js/#_bundling_script  
https://src.fedoraproject.org/rpms/nodejs-packaging/

#### Dependencies:
https://github.com/bitwarden/cli/blob/master/package.json#L76-L93

#### Steps to Create a Package/Local Repository:
1. git clone <src_repo>

2. cd <src_repo>  
.  
.  
.  
3. sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm

4. sudo dnf install chrpath x264-libs desktop-file-utils execstack systemd-rpm-macros zstd # BuildRequires ./<src_sh>

5. fedpkg --release f33 srpm # change release with new versions of Fedora if applicable

6. rpmbuild --rebuild <name_release>.fc35.src.rpm

7. sudo dnf install $HOME/rpmbuild/RPMS/<src_name>-* --skip-broken # mmr has unmet dependencies, not a problem so far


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