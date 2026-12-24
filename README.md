<p align="center">
  <a href="https://www.uncoil.dev"><img src="https://raw.githubusercontent.com/Uncoil-dev/Uncoil/main/docs/images/readme-banner.png" alt="Uncoil: see where your AI agent went wrong" width="100%"></a>
</p>

<p align="center">
  <a href="https://pypi.org/project/uncoil-sdk/"><img alt="PyPI" src="https://img.shields.io/pypi/v/uncoil-sdk?label=uncoil-sdk"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-black"></a>
</p>

# Uncoil Python SDK

Trace your AI agent from Python. Uncoil records each run as one trace: every model call, tool call, retry, failure and cost, and marks the step where a run went wrong.

The SDK source lives in the main repository at [`packages/python-sdk`](https://github.com/Uncoil-dev/Uncoil/tree/main/packages/python-sdk). This repository is its public home on GitHub and holds no code of its own.

## Install

```bash
pip install uncoil-sdk
```

Mind the name: `uncoil` on PyPI belongs to someone else's command-line tool. This SDK is `uncoil-sdk`, imported as `import uncoil`.

Requires Python 3.8 or newer. The SDK does not install the model libraries it traces. Add the extras you use, for example `pip install 'uncoil-sdk[openai]'`.

## Send your first trace

1. Get a free API key on the [API keys page](https://eu.cloud.uncoil.dev/dashboard/api-keys). No card needed. Set it as `UNCOIL_API_KEY`:

   ```bash
   export UNCOIL_API_KEY=uncoil_sk_live_...
   ```

2. Call `uncoil.init()` once at startup.

   ```python
   import uncoil
   from openai import OpenAI

   uncoil.init()  # traces every OpenAI, Anthropic and LangChain call, no client wrapping

   client = OpenAI()
   client.chat.completions.create(
       model="gpt-4o-mini",
       messages=[{"role": "user", "content": "Hello"}],
   )
   ```

3. Run your agent once. The trace shows up in the dashboard in seconds.

No trace? Run `uncoil doctor` in the same folder. It checks your key, region and network, then sends a test trace.

If Uncoil is unreachable, the SDK prints one warning and your agent keeps running.

## Docs

- [Python SDK guide](https://www.uncoil.dev/docs/python)
- [Quickstart](https://www.uncoil.dev/docs/quickstart)
- [Integrations](https://www.uncoil.dev/integrations): LangGraph, CrewAI, Pydantic AI, OpenAI Agents and more
- [Full SDK reference](https://github.com/Uncoil-dev/Uncoil/blob/main/packages/python-sdk/README.md)

## Contributing

Open issues and pull requests in [Uncoil-dev/Uncoil](https://github.com/Uncoil-dev/Uncoil). The SDK only needs its own folder: run `pip install -e '.[test]'` and `pytest` in `packages/python-sdk`. See [CONTRIBUTING.md](https://github.com/Uncoil-dev/Uncoil/blob/main/CONTRIBUTING.md).

## Links

[Website](https://www.uncoil.dev) · [Live demo](https://www.uncoil.dev/demo/project) · [TypeScript SDK](https://github.com/Uncoil-dev/uncoil-js) · [LinkedIn](https://www.linkedin.com/company/uncoil-dev) · [X](https://x.com/uncoil_dev)

## License

[MIT](LICENSE)
