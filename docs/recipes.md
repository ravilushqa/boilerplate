# Recipes

Step-by-step guides for common changes. Each one ends with `make check`.

## Add an HTTP endpoint

1. Put the logic in a business package (see [below](#add-a-business-package)),
   or add a method to an existing one. Return sentinel errors for expected failures.
2. If the handler needs a new method, extend the interface declared in
   `internal/httpserver/handler.go` (or declare a new one there).
3. Write the handler in `httpserver` following `greet`:

   ```go
   type createOrderRequest struct {
   	Item string `json:"item"`
   }

   func (h *handlers) createOrder(w http.ResponseWriter, r *http.Request) {
   	req, err := decode[createOrderRequest](w, r)
   	if err != nil {
   		h.respondError(w, r, http.StatusBadRequest, err)
   		return
   	}

   	order, err := h.orders.Create(r.Context(), req.Item)
   	if err != nil {
   		h.respondError(w, r, statusFor(err), err)
   		return
   	}

   	h.respond(w, r, http.StatusCreated, order)
   }
   ```

4. Register the route in `NewHandler`: `mux.HandleFunc("POST /v1/orders", h.createOrder)`.
   Path parameters: `"GET /v1/orders/{id}"` and `r.PathValue("id")`.
5. Map new business errors in `statusFor`.
6. Add cases to `internal/httpserver/handler_test.go`.

## Add a gRPC method

1. Edit `api/greeter/v1/greeter.proto` (or add `api/<name>/v1/<name>.proto`).
   Follow buf `STANDARD` lint rules: `FooRequest`/`FooResponse` messages,
   `FooService` service names, versioned packages.
2. Run `make generate` and `make breaking`.
3. Implement the method in `grpcserver` (for a new service: a new struct
   embedding `Unimplemented...Server`, registered in `NewServer`).
   Use getters (`req.GetName()`) and builders (`pb.FooResponse_builder{...}.Build()`).
4. Map new business errors in `toStatus`.
5. Add cases to `internal/grpcserver/server_test.go`.

## Remove gRPC and protobuf

For a service with only an HTTP API. Remove everything, not just the server:
leftover buf configs and protoc plugins are dead weight for people and agents.

1. Delete the code and configs: `api/`, `internal/grpcserver/`, `buf.yaml`, `buf.gen.yaml`.
2. `app.go`: remove the `grpcserver` and `google.golang.org/grpc` imports, the
   `health`, `grpcSrv` and `grpcLis` fields, and every use of them (construction,
   `listen("grpc", ...)`, `grpcAddr`, the serve goroutine, `grpc_addr` in the
   start log, `health.Shutdown` and the graceful-stop block in `shutdown`).
3. `app_test.go`: remove the `GRPC` subtest, the `grpc_server_handled_total`
   assertion, the `--grpc-addr` flag and `a.grpcLis.Close()`.
4. `internal/config/`: remove the `GRPC` field and type, and `GRPC` from
   `TestParseDefaults`.
5. `Makefile`: remove the `buf` lines from `generate`, `fmt` and `lint`, and the
   `breaking` target.
6. Tools: `cd tools && go get -tool github.com/bufbuild/buf/cmd/buf@none
   google.golang.org/protobuf/cmd/protoc-gen-go@none
   google.golang.org/grpc/cmd/protoc-gen-go-grpc@none`.
7. `.golangci.yml`: remove the `protogetter` linter and the
   `github.com/golang/protobuf` depguard rule.
8. Port 50051 and `GRPC_ADDR`: `Dockerfile` (`EXPOSE`), `compose.yaml`,
   `chart/values.yaml` (`ports.grpc`), `chart/templates/deployment.yaml` and
   `service.yaml`.
9. `.dockerignore` (`!api/`), `renovate.json` (the `grpc` group).
10. Docs: gRPC mentions in `README.md`, `AGENTS.md`, `docs/architecture.md`,
    and the *Add a gRPC method* recipe above.
11. `make check`, then `grep -rni 'grpc\|proto\|buf' --exclude=go.sum .` should
    find nothing but unrelated words.

## Add a config option

1. Add a field to the right struct in `internal/config/config.go` with
   `default`, `env` and `help` tags. Group related options in a nested struct
   with `embed:"" prefix:"x-" envprefix:"X_"`.
2. Pass the value from `app.go` to the code that needs it
   (as a constructor argument, not the whole `Config`).
3. Add it to the table in `README.md` and, if it differs in production, to `chart/values.yaml` (`env:`).
4. Cover parsing in `internal/config/config_test.go` if it has non-trivial validation.

## Add a business package

1. Create `internal/<name>/`, named after what it does (`billing/`, not `service/`), with a package comment explaining its role.
2. Export a type (`Service` or a more specific name). Make its zero value
   useful; add a `NewX(...)` constructor only when it has dependencies.
3. Export sentinel errors for expected failures.
4. No imports of `httpserver`, `grpcserver` or `config`.
5. Construct it in `newApp` (`app.go`) and pass it to the transports through their `Deps`.
6. Unit test it without any transport.

## Add a dependency (database, cache, client, ...)

Example: PostgreSQL.

1. Add connection options to `config` (e.g. `DB.URL` with `env:"DB_URL"`).
2. Create the client in `newApp` (`app.go`); return an error if it fails, so the
   service does not start half-configured.
3. Wrap data access in its own package (e.g. `internal/db/`), exposing
   methods that business packages call through interfaces they declare.
4. Close the client in `app.shutdown`, after the servers have stopped.
5. If the dependency is required to serve traffic, include its health in
   readiness (`ready` function passed to `debugserver.NewHandler`).
6. Register its metrics in the Prometheus registry created in `newApp` (`app.go`).
7. Add the service to `compose.yaml` for local development and document the
   new variables in `README.md` and `chart/values.yaml`.
