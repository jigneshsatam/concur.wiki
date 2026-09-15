# Configurable Error Propagation Strategies

`concur` controls pool reactions via the `StopOnError` toggle:
- **Resilient Processing (`StopOnError: false`)**: Individual errors don't affect other active workers.
- **Fail-Fast Execution (`StopOnError: true`)**: The first non-nil error triggers an internal short-circuit and cancels the pipeline context.
