# devops-py

Dummy Go service used to practise DevOps pipelines.

Despite the name, the code is Go: `main.go` starts a small service and `pkg/` contains the supporting package. The repository exists to exercise build, test, container and deployment pipelines rather than to provide a real product.

## Run

```bash
make run
make test
```

`make deps` refreshes vendored dependencies.

## License

MIT
