# Changelog

## [2.1.1](https://github.com/chrismeller/gpsd-exporter-dotnet/compare/v2.1.0...v2.1.1) (2026-12-28)


### Dependency Updates

* update amannn/action-semantic-pull-request action to v6.1.5 ([#85](https://github.com/chrismeller/gpsd-exporter-dotnet/issues/85)) ([0eba633](https://github.com/chrismeller/gpsd-exporter-dotnet/commit/0eba6331572341a9c6c6152f609752887a3601a6))
* update dependency dotnet-sdk to v11.0.101 ([#86](https://github.com/chrismeller/gpsd-exporter-dotnet/issues/86)) ([98e3a1e](https://github.com/chrismeller/gpsd-exporter-dotnet/commit/98e3a1e81e22d46e162f4d793b0dd86ab6ab7eff))
* update opentelemetry to 1.22.0 ([#80](https://github.com/chrismeller/gpsd-exporter-dotnet/issues/80)) ([95992ba](https://github.com/chrismeller/gpsd-exporter-dotnet/commit/95992ba7187648c11d7669fd281f96358e5d0ef6))

## [2.1.0](https://github.com/chrismeller/gpsd-exporter-dotnet/compare/v2.0.0...v2.1.0) (2026-12-18)


### Features

* send traces over OTLP and restore ASP.NET Core metrics ([#57](https://github.com/chrismeller/gpsd-exporter-dotnet/issues/57)) ([821f0df](https://github.com/chrismeller/gpsd-exporter-dotnet/commit/821f0df60f1d04db76fa098a54bd0f9723dd4caf))


### Bug Fixes

* **deps:** update dependency dotnet-sdk to v10.0.405 ([#67](https://github.com/chrismeller/gpsd-exporter-dotnet/issues/67)) ([37a47c1](https://github.com/chrismeller/gpsd-exporter-dotnet/commit/37a47c1dd895211ed69a5d280c0a890055617dd9))
* **deps:** update mcr.microsoft.com/dotnet/runtime-deps:10.0-noble-chiseled docker digest to 2a1a908 ([#64](https://github.com/chrismeller/gpsd-exporter-dotnet/issues/64)) ([a58b5d6](https://github.com/chrismeller/gpsd-exporter-dotnet/commit/a58b5d6c1a956fd933dc7c1711e66d49c889c67a))
* **deps:** update mcr.microsoft.com/dotnet/runtime-deps:10.0-noble-chiseled docker digest to 60f122b ([#73](https://github.com/chrismeller/gpsd-exporter-dotnet/issues/73)) ([e615e50](https://github.com/chrismeller/gpsd-exporter-dotnet/commit/e615e502ce083ef2d05752d4cb85b843a049a18d))
* **deps:** update mcr.microsoft.com/dotnet/runtime-deps:10.0-noble-chiseled docker digest to 94c2820 ([#60](https://github.com/chrismeller/gpsd-exporter-dotnet/issues/60)) ([f063ba3](https://github.com/chrismeller/gpsd-exporter-dotnet/commit/f063ba3782920ae47519aa5377b50e94aa2d1c24))
* **deps:** update opentelemetry to 1.22.0 ([#74](https://github.com/chrismeller/gpsd-exporter-dotnet/issues/74)) ([8b23d0a](https://github.com/chrismeller/gpsd-exporter-dotnet/commit/8b23d0a7e0330f4118a98567b38216a1a1c44fdd))

## [2.0.0](https://github.com/chrismeller/gpsd-exporter-dotnet/compare/v1.0.0...v2.0.0) (2026-11-24)


### ⚠ BREAKING CHANGES

* OTLP is now configured with the standard OTEL_* environment variables (OTEL_EXPORTER_OTLP_ENDPOINT replaces Otlp:Endpoint), the log format setting moved to Logging:Console:FormatterName, .NET runtime and process metrics are no longer served on /metrics (they go over OTLP only), and /healthz answers "Healthy" to any method. The old settings are ignored.

### Features

* use Microsoft health checks with a gpsd readiness check ([#52](https://github.com/chrismeller/gpsd-exporter-dotnet/issues/52)) ([561fdfa](https://github.com/chrismeller/gpsd-exporter-dotnet/commit/561fdfadd98c10925596e0909d24bd6461481852))


### Bug Fixes

* **deps:** update mcr.microsoft.com/dotnet/runtime-deps:10.0-noble-chiseled docker digest to 2bb1d48 ([#46](https://github.com/chrismeller/gpsd-exporter-dotnet/issues/46)) ([d3ff661](https://github.com/chrismeller/gpsd-exporter-dotnet/commit/d3ff661b69fbce6b56f92dbb76f63bb5d7cadd6d))
* send the exporter's own logs and metrics over OTLP ([#53](https://github.com/chrismeller/gpsd-exporter-dotnet/issues/53)) ([bd9cf4f](https://github.com/chrismeller/gpsd-exporter-dotnet/commit/bd9cf4f8088fe09ef9fa43dfb220d782ae87151e))


### Code Refactoring

* remove the old host and ship the Aspire-based exporter ([#55](https://github.com/chrismeller/gpsd-exporter-dotnet/issues/55)) ([80f1f1a](https://github.com/chrismeller/gpsd-exporter-dotnet/commit/80f1f1a1503d625e007966b2556eea97d2483906))

## 1.0.0 (2026-11-23)


### Features

* manage releases with Release Please ([#33](https://github.com/chrismeller/gpsd-exporter-dotnet/issues/33)) ([a35701f](https://github.com/chrismeller/gpsd-exporter-dotnet/commit/a35701fd846167b6916fb98765009866a248b670))
