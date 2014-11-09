### writing a lib
* reference all files by lib path inside angled braces. Example: a ohm lib file should reference other ohm files like `#include <lib/ohm/src/emitter.h>`.
* the root of the lib should only contain `src`, `test`, `def.gypi`, `readme.md`, and a `m_.json`.
* the test folder should contain a lib folder which contains a symlink to itself.
* gyp's must be in working directory

### m_.json
Will contains lib dependencies. 
