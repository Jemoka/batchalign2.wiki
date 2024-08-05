Hello! Here we collect some common troubleshooting tips when Batchalign doesn't work. 

# Start Troubleshooting
First, to confirm your error, run Batchalign in debug mode:

```bash
batchalign -vvvv [verb] [arguments]
```

for instance:

```bash
batchalign -vvvv align ~/ba_data/input ~/ba_data/output
```

If you encounter an error, identify the **last line** of the Batchalign error output. It should usually be some coloured text placed *after* the big red box outlining the error location. It usually is shaped `[Something]Error: [error message]`. 

Once you have done this, scroll down to the matching error type to learn more.

# ConnectTimeout

```python
ConnectionTimeout: (MaxRetryError("HTTPSConnectionPool(host='[some website]')")
```

where `some website` is usually `huggingface.co` or `api.rev.ai`. 

This means we cannot reach the servers—the former, Huggingface, for model serving and the latter, Rev.AI, for ASR. Ensure those websites are accessible from the device where you are running Batchalign + also for your institution.