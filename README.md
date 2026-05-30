# High Win-Rate Solana AI Oracle
To use this with LlamaIndex Agents, copy this exact code:

from llama_index.core.tools.openapi import OpenAPIToolSpec
tool = OpenAPIToolSpec(url="[https://raw.githubusercontent.com/sximen12345-netizen/solana-memecoin-sentiment-oracle/refs/heads/main/openapi.json]")
