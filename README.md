# caepe

```go
var app = caepe.New(
    context.Background(),
    onion.WithContainer(di.NewContainer()),
    onion.WithProviders(cfg, logger),
    onion.WithLayers(infrastructure.New(), domain.New(), application.New(), www.New()),
)

if err = app.Listen(); err != nil {
    log.Error().Err(err).Send()
    os.Exit(1)
}
```