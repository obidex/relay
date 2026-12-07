# ALERT — `jahjah-sql-live` disabled itself

<!-- index: ALERT — the sql-live job hit its failure cap and turned itself off -->

**When (UTC):** 2026-12-07T03:19:16Z
**Box:** `germany-vpn`
**Unit:** `jahjah-sql-live.timer` — `systemctl disable --now` has been run on it. **It will not come back on
its own, and it will not come back after a reboot.**

## Why

The job failed **3 times in a row** (cap is 3).

Last failure: 3 of 158 suite(s) did not pass against live: record_numbers_cs_rc_dn_tests (line 244, P0001) sales_order_price_marks_tests (line 115, P0001) shipment_documents_shipment_key_tests (line 131, 42501)

## What is no longer happening

See the `jahjah-sql-live` row in `docs/runbooks/automations.md` for what this job does. Until
someone re-enables it, it is not being done at all.

## How to look into it

    tail -50 /opt/jahjah/sql-live.log
    systemctl status jahjah-sql-live.service
    journalctl -u jahjah-sql-live.service -n 100

## How to bring it back

Fix the cause first, then:

    rm -f /opt/jahjah/sql-live/state/consecutive-failures
    systemctl enable --now jahjah-sql-live.timer
