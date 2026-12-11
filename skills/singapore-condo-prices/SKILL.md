---
name: singapore-condo-prices
description: Use when the user asks what a Singapore condo or executive condo (EC) sold for, how prices moved, which condos near an MRT station or in an area are cheapest or best for resale, how much sellers made or lost, or to compare two condos or two places. Answers come from the Property How Much MCP server, built on URA's records of private home sales.
---

# Singapore condo prices

The `property-how-much` MCP server has the sale prices of Singapore private condos and ECs from URA's records of private home sales (caveats lodged), updated daily. It has no HDB flats, landed homes or rents.

## Which tool to call

1. **search** first, with the user's words: a condo name ("Clavon"), a place ("bukit batok"), a district ("D23"), a TOP year ("2027 TOP") or a set in words ("freehold condos near bukit batok mrt").
   - One condo: you get its prices.
   - A set: you get the set with each condo's figures.
   - A place name: you get the choices, each with a typed id (`condo:…`, `station:…`, `district:…`).
2. **get** with one id from search: a condo's full prices, or a place's summary and its condos.
3. **analyze** to rank, filter or sum up a set of condos (near a station, in a planning area or district, a TOP year, or all of Singapore), or to get the profit and loss of resales by year bought, year sold, years held or bedrooms.
4. **compare** with two ids: two condos or two places side by side.
5. **history** with a condo id and a unit: the sales of that one unit. Unit numbers need a Premium plan.

## How to answer

- Each answer has `aboutThisData`: the source and the meaning of each figure. Use it, and say what each number is (median price, $psf, a count of resales).
- Give the user the links to the pages on propertyhowmuch.sg that come with each answer.
- Each resale is matched to the same unit's earlier sale, so its profit or loss is for that unit. Say so when you quote a profit or loss.
- The figures are past sales. They are not a valuation and not advice.

## Sign-in

The server asks the user to sign in with a Property How Much account the first time. A free account has a small number of lookups; Lite and Premium have no limit. Plans: https://www.propertyhowmuch.sg/pricing
