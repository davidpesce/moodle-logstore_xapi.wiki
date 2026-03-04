# Contributing

Thank you for your interest in contributing to the Moodle Logstore xAPI plugin! This guide covers how to set up a development environment, add support for new events, change existing statements, and run tests.

## Setting Up for Development

### 1. Fork and Clone

1. [Fork the repository](https://github.com/davidpesce/moodle-logstore_xapi/fork) on GitHub.
2. Navigate to the plugin directory within your Moodle installation:
   ```bash
   cd /path/to/moodle/admin/tool/log/store
   ```
3. If you previously installed the plugin via ZIP, remove the existing `xapi` folder.
4. Clone your fork:
   ```bash
   git clone git@github.com:YOUR_USERNAME/moodle-logstore_xapi.git xapi
   cd xapi
   ```

### 2. Install Dependencies

Install PHP dependencies using Composer:

```bash
php -r "readfile('https://getcomposer.org/installer');" | php
rm -rf vendor
php composer.phar install --prefer-source
```

### 3. Enable the Plugin

Follow the [[Installation]] guide to enable and [[Configuration|configure]] the plugin on your development Moodle instance.

### 4. Create a Branch

Always create a feature branch for your changes:

```bash
git checkout master && git pull && git checkout -b your-branch-name
```

## Code Architecture

The plugin follows a layered architecture:

- **Repository (Data layer)** — Reads and writes data from Moodle's database, the LRS, and other external sources.
- **Service (Business layer)** — Operates on data and transforms it from Moodle's event structure into xAPI statement format.

Key directories:

| Directory | Purpose |
|---|---|
| `src/transformer/events/` | Transformer functions that convert Moodle events to xAPI statements |
| `src/transformer/utils/` | Shared utility functions used across transformers |
| `src/transformer/` | Core transformer logic including the event function map |
| `tests/` | PHPUnit test cases structured to mirror the transformer directory |
| `classes/` | Moodle plugin classes (tasks, observers, settings) |
| `db/` | Database schema and upgrade scripts |
| `lang/` | Language strings |

## Adding Support for a New Event

If you want to emit xAPI statements for a Moodle event that isn't currently supported (see [[Supported Events]]):

### 1. Identify the Moodle Event

Find the event you want to support from [Moodle's event list](https://docs.moodle.org/dev/Event_2#Existing_events). Note the full event class name (e.g. `\mod_forum\event\discussion_deleted`).

### 2. Create the Transformer Function

Create a new PHP file in `src/transformer/events/` following the existing directory structure. The subdirectories match the Moodle module name (e.g. `core`, `mod_assign`, `mod_quiz`) and the file is named after the event.

For example, to add `\core\event\course_deleted`, create:
`src/transformer/events/core/course_deleted.php`

Use an existing transformer as a template. A good starting point is [`core/course_completed.php`](https://github.com/davidpesce/moodle-logstore_xapi/blob/master/src/transformer/events/core/course_completed.php).

Make sure:
- The namespace matches the file path from the `src` directory.
- The function name matches the event name.
- The function returns an array of xAPI statement arrays.

### 3. Register the Event

Add your event to the map in [`src/transformer/get_event_function_map.php`](https://github.com/davidpesce/moodle-logstore_xapi/blob/master/src/transformer/get_event_function_map.php):

```php
'\core\event\course_deleted' => 'core\course_deleted',
```

The key is the full Moodle event class name, and the value is the path to your transformer function relative to `src/transformer/events/`.

### 4. Write Tests

Create a test directory in `tests/` that mirrors the transformer path. Each test case consists of 4 files:

| File | Purpose |
|---|---|
| `test.php` | Runs the test and specifies which directory contains the test data |
| `data.json` | Mock Moodle database records |
| `event.json` | Mock logstore event data |
| `statements.json` | Expected xAPI statement output |

See existing tests for examples, such as [`tests/all/course_module_viewed/`](https://github.com/davidpesce/moodle-logstore_xapi/tree/master/tests).

### 5. Run Tests

```bash
./vendor/bin/phpunit
```

## Changing Existing Statements

To modify the xAPI output for an event that's already supported:

### 1. Find the Transformer

Look at an existing xAPI statement from your LRS. Inside `statement.context.extensions`, find the property with the URL `http://lrs.learninglocker.net/define/extensions/info`. The `event_function` value (e.g. `\src\transformer\events\mod_quiz\attempt_submitted`) tells you the file path of the transformer function.

Alternatively, look up the event in [`get_event_function_map.php`](https://github.com/davidpesce/moodle-logstore_xapi/blob/master/src/transformer/get_event_function_map.php) to find the transformer path.

### 2. Modify the Transformer

Edit the transformer function to produce the desired xAPI output.

### 3. Update Tests

Update the corresponding `statements.json` file in the test directory to match your expected output, then verify:

```bash
./vendor/bin/phpunit
```

## Submitting Your Changes

1. Commit your changes:
   ```bash
   git add -A && git commit -m "Description of your changes"
   git push origin your-branch-name
   ```

2. [Create a pull request](https://help.github.com/articles/creating-a-pull-request-from-a-fork/) from your fork to the main repository.

3. Your changes will be reviewed by a maintainer and merged when ready.

## Reporting Issues

If you find a bug or want to request a feature, please open an issue on the [GitHub Issue Tracker](https://github.com/davidpesce/moodle-logstore_xapi/issues).