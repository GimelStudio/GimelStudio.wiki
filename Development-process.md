# Development process

**Gimel Studio is written in Dart with the Flutter framework.** The Gimel Studio repositories are hosted in the [Github Organization](https://github.com/GimelStudio) on GitHub. 

To help develop Gimel Studio, you will eventually need to become familiar with our processes and conventions.

## Getting started with Flutter/Dart

If you are completely new to Dart and Flutter, you can find documentation to get started learning Flutter [here](https://docs.flutter.dev/get-started/learn-flutter).

## Setting up your development environment

To setup your development environment for Gimel Studio development, you need to setup Flutter and Dart.

1. Install Flutter and Dart for your system following the instructions at [docs.flutter.dev](https://docs.flutter.dev/get-started/install).
2. Ensure that Flutter is on your path and installed correctly by running ``flutter doctor -v``. You should see a green check-mark by the platform you are developing on. For example, on Windows you should see ``[√] Windows Version (Installed version of Windows is version 10 or higher)``. 

Developing for the web requires the Chrome browser to be installed on your system.

## Running the code

1. Run ``flutter pub get`` to fetch the dependencies.
2. If you are using VSCode (or VSCodium) as your IDE, in the lower right corner you can select a device from the list of available devices.
3. Finally, press ``F5`` on your keyboard to build and launch the application. Alternatively, you can run ``flutter run`` in your terminal.

## Styleguides

### Dart Code

Dart code should follow the [Effective Dart guidlines](https://dart.dev/effective-dart). 

The line length for the Gimel Studio codebase is ``120`` characters.

You can auto-format your code by running ``dart format . -l 120`` in your terminal.

### Git Commit Messages

* Use the present tense ("Add feature" not "Added feature")
* Use sentence case except for referencing a file, method, function, class, etc in the code
* Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
* Limit the first line to 72 characters or less
* Reference issues and pull requests liberally after the first line

## Stacked 

For **state management** Gimel Studio uses [Stacked](https://stacked.filledstacks.com/docs/getting-started/overview): an MVVM framework for building maintainable applications. See the [Stacked documentation](https://stacked.filledstacks.com/docs/getting-started/overview) to learn how it works. 

### Stacked CLI Commands

A list of the Stacked CLI commands you may use when you contribute code.

- Use ``stacked generate`` to re-sync the generated files. If you find that the IDE linter is telling you that some files in the ``tests`` folder have errors, running this command will update them and resolve the IDE errors.

- **Global widget**: Use ``stacked create widget gs_<widget_name>`` to create a new global widget in the ``lib/ui/widgets/common/`` folder. The ``gs_`` prefix is used for common widgets that are common across the application (dropdowns, buttons, etc.).

- **Local widget**: Use ``stacked create widget <widget_name> --path 'ui/widgets/<the_area_folder>/widgets'`` to create a new widget for a specific area of the application. If you are needing to create a widget inside of a sub-widget, change the ``path`` in the command above accordingly. 

- **Service**: Use ``stacked create service <service_name>`` to create a new service in the ``lib/services/`` folder.