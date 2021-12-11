`deno-aoc` is designed to be partially compatible with [caderek's aocrunner](/caderek/aocrunner), though there are some differences.

## The CLI

While you would use `aocrunner` through NPM or similar software, `deno-aoc` is a tool you install on your computer ([Instructions](/Samplasion/deno-aoc)).

You can bootstrap a project with `aocrunner` by running `npm aocrunner init` from outside the directory, which will then ask you a series of questions, such as language and package manager. Being an arguably simpler project based on Deno, `deno-aoc` doesn't need to know that much, so you can just run `aoc init` (with an optional `--year` flag to specify the year, defaulting to the current year). **IMPORTANT**: You must create the directory you want your files to reside in _before_ running the command. For example:

```
$ mkdir aoc2021
$ cd aoc2021
$ aoc init -y 2021
```

To interface your code with AoC through `aocrunner`, you can use `npm start <day>` to both init the directory and start watch mode. With `deno-aoc`, you have a set of commands you can use:

* `aoc init <day>` to init the directory, which must run separately from:
* `aoc run <day>` (or `aoc run all`) to run a solution;
* `aoc download <day>` to download a day's input;
* `aoc submit <day>` to submit your solutions (which must have been obtained beforehand with `aoc run <day>`;
* `aoc regen` to either update the stars listing in the main README.md or to (re-)download the text of a challenge in a day's README.md.

## Using the tool

If you have a project made with `aocrunner`, you can pretty much use it as-is with `deno-aoc`, but you must change a couple things:

* The `.aocrunner.json` file is simply named `.aoc.json` (but the contents are the same).
* Instead of importing from `"aocrunner"`, you must import from `"https://deno.land/x/aoc@$VERSION/mod.ts"` (where `$VERSION` is the latest version of the tool, found at [https://deno.land/x/aoc](https://deno.land/x/aoc).
  * It's important to specify a version tag in the URL, to avoid unintentionally breaking if a major release comes out that changes the API in a non-backwards compatible way.
* You can delete the `dist/` directory: it's unused.
* You can delete `node_modules/` and all files that belong to Node.js and NPM (or Yarn or pnpm).
* You can delete `tsconfig.json` if you didn't edit it.
* You can delete all files belonging to Prettier.

### About the `trimTestInputs` option

I marked this flag as deprecated because I think the inputs should be handled by the user. Instead of using `trimTestInputs`, consider using the [`usefultags`](https://deno.land/x/usefultags) module. The `trimTestInputs` flag is a no-op.