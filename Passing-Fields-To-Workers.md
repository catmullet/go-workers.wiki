### Adding Field Values
Fields can be passed to worker functions as configuration values via the `AddField` method.  It accepts a key and a value.
If you are passing a struct it should likely be a Pointer.
Fields although concurrent safe should only be used for configuration at the start of your worker function.

<img src="https://raw.githubusercontent.com/catmullet/go-workers/assets/constworker2.png" alt="worker" width="35"/> **ONLY** use the `Send()` method to get data into your worker. It is not shared memory unlike the fields.
```go
worker := worker.NewWorker(ctx, workerFunction, 100).AddField("message", "Hello World")
```
### Getting Field Values
To get the fields in the worker function use the `BindField` method.
Only use this function outside of the for loop. Create a variable of the same type you are trying to get out of fields and pass a pointer of it into the `BindField` method along with the key.

```go
func workerFunction(w *worker.Worker) error {

    // Pull in fields outside of for loop only.
    var message string
    w.BindField("message", &message)

    for in := range w.In() {
        // Use message variable here
    }
    return nil
}
```