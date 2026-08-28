## 2024-05-24 - Command Injection in Task Scheduler
**Vulnerability:** Subprocess executed with `shell=True` using unsanitized user/DB input (Command Injection risk).
**Learning:** In python task schedulers taking commands directly as strings, using `shell=True` exposes the system to complete compromise if the input string contains shell metacharacters (e.g. `;`, `&`, `|`).
**Prevention:** Always use `shell=False` and pass a list of arguments (using `shlex.split()`) when executing system commands with `subprocess.Popen` or similar functions, avoiding shell invocation.
