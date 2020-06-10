The following error codes are returned when executing Scout:
- `0` when everything went well
- `1XX` when the run was unable to complete
  - `101` if it's an authentication failure
  - `101` if it's an execution initialization failure
  - `130` when the execution was cancelled by the user
- `2XX` when the run was able to complete but exceptions were handled
  - `200` no additional details