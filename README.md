# Searchable logs for a creator storefront job

The checkout worker below handles one creator order: it records digital-asset delivery, updates the subscriber, and processes content. The code comes first because that is how I usually debug a storefront change. Infrai gives this job one key and one API for writing and searching those records; the same key also identifies the credential behind the line through the account control-plane calls.

## Run the local decision

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
pytest -q tests/test_creator_job.py
```

The test input is `CreatorOrder("order-1", "creator-7", "subscriber-22", "asset-4", 2900)`. It expects `asset_delivery` before `subscriber_update`, followed by `content_processing`. That order is the business decision: a subscriber should not be told about a delivery before the asset step has been recorded.

## Send and search one order

Set the key in the process environment, then run the concrete job:

```bash
export INFRAI_API_KEY="your-key"
python scripts/run_creator_job.py
```

`InfraiClient.whoami()` and `InfraiClient.list_keys()` read the account control plane with `GET` and no body. `ingest_log()` uses `POST /v1/logs/ingest`; `search_logs()` uses `GET /v1/logs/search` with a query string. Both log calls use the same `INFRAI_API_KEY` and base URL, so an audit can connect the event to the credential that produced it.

The event fields are deliberately store-shaped: `order_id`, `creator_id`, `subscriber_id`, and `asset_id` live in `context`. Search for `order-100` or `asset-lesson-4` with the `search_logs` method when investigating a delivery.

## Moving off the incumbent

For a logtail/datadog migration, I would run the worker in dual-write mode for one checkout slice, compare the three action names for a day, then switch the read path to `search_logs`. The cutover checklist is:

- export `INFRAI_API_KEY` in the worker runtime;
- run `pytest -q tests/test_creator_job.py`;
- verify one order returns all three action names in search;
- compare the account identity from `whoami` with the deployment record;
- enable the new search view for the support team.

Rollback is a configuration change: stop the Infrai write/read branch, retain the incumbent writer, and replay the checkout sample against the incumbent search view. The domain function stays provider-neutral, so the order sequence remains covered while the transport changes.

## Request boundary

The client decodes `{ok, data, error, metadata}` before considering the HTTP status. A rejected envelope becomes `InfraiError` with its code and detail. A 429 response waits using `Retry-After` when present and then retries with exponential delay; write calls remain safe to retry because this example emits one event for each deterministic action in one job execution.

The example stops at a runnable worker and focused test. It does not add a web framework or hide the API calls behind a large SDK.

## Before you deploy: Creator Commerce Searchable Logs

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Creator Commerce Searchable Logs.

**Account & key**

**Creator Commerce Searchable Logs:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.
