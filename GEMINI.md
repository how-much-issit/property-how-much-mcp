# Property How Much

The `property-how-much` MCP server has the sale prices of Singapore private condos and executive condos (ECs) from URA's records of private home sales, updated daily. It has no HDB flats, landed homes or rents.

- Call `search` first with the user's words (a condo, a place, a district, a TOP year or a set in words). It gives a condo's prices, a set with each condo's figures, or choices with typed ids.
- `get` gives one id. `analyze` ranks, filters and sums up a set, or gives the profit and loss of its resales. `compare` gives two ids side by side. `history` gives the sales of one unit (Premium).
- Each answer has `aboutThisData` and links to propertyhowmuch.sg. Give the user the links. The figures are past sales, not valuations or advice.
- The first call asks the user to sign in (`/mcp auth property-how-much`).
