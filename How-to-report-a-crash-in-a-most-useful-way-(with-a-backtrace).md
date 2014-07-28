## Obsolete page, please see [this page on a new Wiki at wiki.vifm.info](http://wiki.vifm.info/index.php?title=How_to_report_a_crash_in_a_most_useful_way_(with_a_backtrace)).

1. Start debugging session using `gdb`.

  Run `gdb vifm` or `gdb ./vifm` (if debugging version that is not installed) in shell.

2. Run vifm under debugger.

  Execute `run` command in the command prompt of the `gdb`.

3. Make debugging process stop.

  Make vifm crash.

4. Redirect output of `gdb` commands to a file.

  Execute `set logging file {out-file}` in the command prompt of the `gdb`, where
  `{out-file}` can be for example: `~/vifm-crash.bt`.

  Execute `set logging on` on the command prompt of the `gdb` to enable logging.

5. Output back trace with values of all local variables.

  Execute `bt full` (`backtrace full` is full form of the command) in the command prompt of the `gdb`.

6. Quit `gdb`.

  Execute `quit` command (or just `q`, or even `ctrl-d` shortcut) in the command prompt of the `gdb`.

7. Send file with the logged `bt` command (e.g. ~/vifm-crash.bt) as an attachment to the maintainer (xaizek@openmailbox.org).

  One might want to archive it, e.g. by running `gzip {file}`, which will
  replace `{file}` with `{file}.gz`, but it's not required.

  When it's a new bug report rather than reply to a request for more
  information, it'd nice to see two more things:
    * Description of how crash can be reproduced.
    * Version of vifm (output of `vifm --version` is preferable).