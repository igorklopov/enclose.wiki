EncloseJS packaging rules dont break your code, and preserve the ability to
run the project without EncloseJS (in node environment).

Along with input javascript file (entry file of your project) you can include
other files into the package, using several ways. "Include file into the
package" means that the file is not needed to be on disk after compilation.
It is placed into EncloseJS internal (in-package) file system, and accessible
from code inside the package.

### Types of files

EncloseJS distinguish:

* Files with javascript code. They are compiled to machine code when included
into package. EncloseJS implicitly includes such a file when `require('script')`
is encountered in your code. `'script`' must be a literal (not an expression)
to make 'script' included. 'script' can be a node package name. So, that package
[main file](https://docs.npmjs.com/files/package.json#main) will be included
with it's further dependencies.

* Files with raw content. They are included as is. EncloseJS implicitly
includes such a file when `path.join(__dirname, 'asset')` is encountered in
your code. `'asset`' must be a literal (not an expression) to make
'asset' included. So, you are encouraged to use the expression
`fs.readFileSync(path.join(__dirname, 'asset'))` to properly run the code
in node environment, and to read the file from inside the compiled package.

* Directory listing. Included if you need to call `fs.readdirSync` from inside
the package (for example to enumerate plugins, that are already included as
javascript files). There is no way to include directory listing implicitly.
See explicit packaging.

### Explicit packaging
