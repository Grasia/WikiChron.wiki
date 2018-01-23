I like to develop and test everything independently, so I try to design so that the different pieces that are part of the Wikichron architecture are isolated enough to do so.

# Testing Wikichron architecture
In python, every `.py` source file is considered a _module_, a folder which contains a set of modules is called a _package_. Importing modules and making them independently executables has become a pain since python 3 ([see this](https://stackoverflow.com/questions/47319423/import-a-module-from-both-within-same-package-and-from-outside-the-package-in-py)). So here there is some guidance in order to test the packages that belongs to Wikichron main source code.

## modules in lib/
If you want to test the packages located in lib/, you have to use the -m switch and to be outside of that folder.

Suppose, for instance, that you want to test the module `lib.metric.metrics_generator`. You would have to be in the root of wikichron source code and run:
`python -m lib.metrics.metrics_generator`

## Dash UI modules
If you want to test any modules which corresponds to the UI elements of Wikichron, namely: side_bar, main, app or tabs_bar, you can directly run them using `python3 <name of python source file>` and with the browser go to `http://127.0.0.1:port` where port will be given to you in the terminal output.

For instance, if you want to test just the side_bar component, run `python3 side_bar.py` and go to http://127.0.0.1:8052/

# Testing external libraries / dependencies
This is better addressed. Just go to the library's github and follow the instructions given there.
If you want, for instance, test the grasia_dash_components library, download [its source code](https://github.com/Grasia/grasia-dash-components) and run `npm test` within the source root directorty.