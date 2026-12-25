# Trading Masters — shareable Kimi Skills

This release contains three independent Agent Skills for family use in Kimi:

- `skills/chiyou-fengji-mentor.zip` — 持有封基
- `skills/xiaokashu-mentor.zip` — 小卡叔
- `skills/hedge-fund-masters-mentor.zip` — 对冲基金大师

These files contain the latest generated Skill packages and do not contain Tushare tokens, `.env` files, private PDFs, the PostgreSQL database, or live API credentials.

## Kimi use

Import the ZIP files in Kimi Work, then select the installed Skills in Kimi mobile. A Skill supplies the investment research framework and response rules. It does not itself provide real-time market data. For current prices, connect a separate authenticated Trading Masters API/MCP service; never put a provider token in a Skill or public repository.

See `documentation/kimi_import_guide.md` and `documentation/kimi_trading_masters_integration.md` for the import and live-data boundary.

## Versioning

`MANIFEST.sha256` records the release file hashes. Rebuild and publish a new release when the Skill content changes.
