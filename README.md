> **☕ Support my work**
>
> If this project has helped you, consider supporting my work on [**Buy Me a Coffee**](https://buymeacoffee.com/j6oiubzfnh).

# home_llm

Home LLM serving configurations.

## DGX Spark: Qwen3.8 Flash-Next

Complete Portainer / Docker Compose configuration: [qwen38-flashnext-dgx-spark.yaml](qwen38-flashnext-dgx-spark.yaml).

| Setting | Value |
| --- | --- |
| Hardware | DGX Spark GB10, ARM64, tensor parallelism 1 |
| Image | `vllm/vllm-openai:qwen38-flash-next` |
| Model | `iSkye/Qwen3.8-Flash-Next-NVFP4-ablit-a070` |
| API port | `8420` on host, `8000` in container |
| Served model name | `qwen3.8-flash-next-ablit` |
| Maximum context | 262,144 tokens |
| Maximum sequences | 4 |
| Batched tokens | 4,096 |
| MTP | 3 speculative tokens |
| KV / SSM cache | FP8 / BF16 |
| PLE | CPU offload with packed table |
| Vision | Maximum 1 image per request; video disabled |

### Deploy

1. Use a Docker standalone / Portainer environment with NVIDIA GPU support on the Spark.
2. Set `HF_TOKEN` through Portainer stack environment variables, or an uncommitted local `.env` for Compose. Do not commit the token.
3. Verify the host model mount: `/home/darkmatter2222/models:/models`.
4. Paste the complete YAML into Portainer, or run:

   ```bash
   docker compose -f qwen38-flashnext-dgx-spark.yaml up -d
   ```

5. When replacing an existing deployment, retain its stack/project name to reuse the named cache volume, and recreate the container so it starts with clean image files. Do not remove model data or volumes.
6. Follow startup logs, then check readiness:

   ```bash
   docker logs -f qwen38-flashnext-vllm
   curl --fail http://localhost:8420/health
   curl --fail http://localhost:8420/v1/models
   ```

The configuration reuses the local checkpoint and builds or verifies the packed PLE table. Initial startup can take substantial time. The health check allows a 120-minute startup period; this is not a startup-time guarantee.

### Patch behavior and troubleshooting

Mia patches are pinned to commit `b7c5da1a9e7448a14b480deee66eda3799b1eb43` of [the single-Spark recipe](https://github.com/MiaAI-Lab/Qwen3.8-Flash-Next-Single-DGX-Spark). The image tag itself is not digest-pinned.

- Patches are staged and syntax checked before installation.
- Original files are backed up inside the container; installation errors trigger restoration.
- Successful installation records hashes of the actual installed paths. Restart verification skips reapplication when those hashes match.
- PLE blank-line differences are tolerated only when normalization preserves the Python AST. Semantic anchor mismatches stop startup and print a `PLE SOURCE DIAGNOSTIC` block.
- Restart policy is `on-failure:3` while validating this deployment. Change it to `unless-stopped` after confirming stable service if desired.

The earlier `FileNotFoundError` for `vllm/ple_layer_patched.py` came from hashing staging names rather than installed paths. This configuration fixes that mapping by iterating over `targets.values()`.

### Validation status

YAML parsing, shell syntax, embedded Python compilation, eight-file installation, checksum recording, restart verification, and modified-file detection were checked locally using temporary fixture files. The Spark logs confirmed that upstream patch generation completed. Full GPU startup and inference still require confirmation on the host.
