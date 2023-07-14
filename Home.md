![PyScript_logo](https://github.com/peracine/PyscriptDemo/assets/27011431/380ff0b1-8af9-46b0-b6e4-e503f857fb35)  
# PyScript

## Presentation
[PyScript](https://pyscript.net) (1st release november 2017) is a framework written in Python and TypeScript that allows users to create Python applications in the browser.  
It is an open source project ([GitHub](https://github.com/pyscript/pyscript) - Apache-2.0 license) maintained mostly by Anaconda developers.

## Concept
The PyScript library provides HTML tags for embedding and executing Python code in your browser.  
PyScript is built using [Pyodide](https://pyodide.org/en/stable/), the WebAssembly port of CPython, which is compiled using [Emscripten](https://emscripten.org/).

![pyodide-pyscript](https://github.com/peracine/PyscriptDemo/assets/27011431/d2dc126d-04d1-4a25-b31b-504f3a5290d7)  

## Implementation
**Page - Head**  
The [pyscript](https://pyscript.net/latest/pyscript.js) script is required in the header in order to run Python code in the browser.

**Page - Body**  
`<py-config>` configuring and importing modules.  
`<py-script>` code to execute.  
`<py-repl>` code to evaluate.

**API**  
[Element](https://docs.pyscript.net/latest/reference/API/element.html) manipulating the DOM  
[Display](https://docs.pyscript.net/latest/reference/API/display.html) updating the DOM  
[@when](https://docs.pyscript.net/latest/reference/API/when.html) event handler

**Event handling**  
Handling events can be done with the `@when` decorator or the `py-*` attribute (https://docs.pyscript.net/latest/reference/API/attr_to_event.html).  
Elements can be added dynamically with `addEventListener` like in Javascript (https://docs.pyscript.net/latest/guides/event-handlers.html).

**Packages**  
Due to WebAssembly restrictions, some modules require customization in order to work with Pyodide.  
This list is available on GitHub: [packages](https://github.com/pyodide/pyodide/tree/main/packages).  
More information om packages: [package restrictions](https://docs.pyscript.net/latest/reference/faq.html#what-packages-can-i-use-can-i-use-anything-from-pypi)

**Interactions between Python and Javascript**  
The code can be written in both Python or Javascript.  
Thanks to Pyodide, it is possible to pass objects between Javascript and Python ([How to Pass Objects from PyScript to Javascript (and Vice Versa)](https://docs.pyscript.net/latest/guides/passing-objects.html)).

## Demo
The repository must be cloned into the local directory.  
The HTTP Server can be started with the following instructions:
```console
>>conda activate base
>>python -m http.server --directory "Path/To/Directory"
```
The application will be available at this address: http://localhost:8000/

## Conclusion
**Pros**  
* Fast learning curve.
* Non-opinionated frontend.
* Managing Python environment per application.
* REPL interface.
* Major browsers/platforms are well supported.

**Cons**  
* Slow startup but they are working on it ([PyScript loading slowly](https://docs.pyscript.net/latest/reference/faq.html#why-is-pyscript-loading-so-slowly-why-cant-we-put-things-behind-a-cdn)).
* Frequent breaking changes.
* Error messages can be obscure.
* Package maintenance relies heavily on the community.
* Some important packages are still missing or are not compatible.

This new framework will make the life easier for developers and DevOps and can improve the performance by getting access directly to the data (sqlalchemy, requests...) _if the required package is available_.  
Breaking changes will decrease in the future, but the most of the critical packages required customizations (pandas, scikit, sqlalchemy...) and few will not/cannot be integrated at all. Before going further, testing external modules or checking their availability in the Pyodide repo is mandatory.

## References
* [PyScript.net](https://pyscript.net)
* [Pyiodide.org](https://pyodide.org)