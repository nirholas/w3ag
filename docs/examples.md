# w3ag examples

Requests to the hosted W3AG MCP server and the shape of the specification.

## Specification structure

```text
Principles (4)
  └── Guidelines (14)
        └── Success Criteria (57)
              └── Techniques & Patterns
```

## MCP endpoint

```text
https://modelcontextprotocol.name/mcp/w3ag
```

## Get the overview

```bash
curl -X POST https://modelcontextprotocol.name/mcp/w3ag \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_w3ag_overview","arguments":{}}}'
```

## Get one guideline by topic

```bash
curl -X POST https://modelcontextprotocol.name/mcp/w3ag \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_guideline","arguments":{"topic":"wallet"}}}'
```

## List the tools

```bash
curl -X POST https://modelcontextprotocol.name/mcp/w3ag \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```


Every snippet above is taken from the [repository documentation](https://github.com/nirholas/w3ag#readme).
