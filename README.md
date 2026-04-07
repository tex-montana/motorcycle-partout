# Motorcycle Part-Out Estimator

A personal research tool for evaluating salvage motorcycles at Copart auctions.

## What it does

Given a Copart lot URL, this tool:
1. Parses the motorcycle year, make, and model from the listing
2. Searches eBay sold listings for common parts from that specific bike
3. Estimates the total part-out value across ~15 part categories
4. Uses an AI model to provide a buy/pass recommendation based on current bid vs estimated part-out value

## Purpose

Personal use only. Helps me decide whether a salvage motorcycle at auction is worth buying for parts resale.

## Tech stack

- Python / Playwright
- eBay Marketplace Insights API
- FastAPI
- DeepSeek LLM
