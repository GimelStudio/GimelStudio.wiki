# Development process


## Styleguides

### Git Commit Messages

* Use the present tense ("Add feature" not "Added feature")
* Use sentence case except for referencing a file, method, function, class, etc in the code
* Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
* Limit the first line to 72 characters or less
* Reference issues and pull requests liberally after the first line

### Dart Code

Dart code should follow the [Effective Dart guidlines](https://dart.dev/effective-dart). 

The line length for the Gimel Studio codebase is ``120`` characters.

You can auto-format your code by running ``dart format . -l 120`` in your terminal.

## Stacked 

For **state management** Gimel Studio uses [Stacked](https://stacked.filledstacks.com/docs/getting-started/overview): an MVVM framework for building maintainable applications. See the [Stacked documentation](https://stacked.filledstacks.com/docs/getting-started/overview) to learn how it works. 

### Stacked CLI Commands

A list of the Stacked CLI commands you may use when you contribute code.

- Use ``stacked generate`` to re-sync the generated files. If you find that the IDE linter is telling you that some files in the ``tests`` folder have errors, running this command will update them and resolve the IDE errors.

- **Global widget**: Use ``stacked create widget gs_<widget_name>`` to create a new global widget in the ``lib/ui/widgets/common/`` folder. The ``gs_`` prefix is used for common widgets that are common across the application (dropdowns, buttons, etc.).

- **Local widget**: Use ``stacked create widget <widget_name> --path 'ui/widgets/<the_area_folder>/widgets'`` to create a new widget for a specific area of the application. If you are needing to create a widget inside of a sub-widget, change the ``path`` in the command above accordingly. 

- **Service**: Use ``stacked create service <service_name>`` to create a new service in the ``lib/services/`` folder.