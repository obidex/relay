# SQL suites against LIVE — nightly

<!-- index: nightly SQL suites vs LIVE — PASS 178/178 in 267s -->

**Generated (UTC):** 2026-12-11T03:15:13Z
**Verdict:** **PASS** — all 178 suites passed against the live database.
**Suites from:** `obidex/jahjah-internal` `main` at `16a2b81`
**Migrations:** in step — all 279 migrations on main are applied on live, and live has none main lacks (newest `20261130290000`)
**Browser runs on the shared database:** none open
**Ran for:** 267s

This is the nightly run of the always-rollback SQL test suites against the **live** database, from
the work engine. Pull-request CI runs the same suites in a throwaway database built from the
repository; this run is the one that sees live. **Stale by more than ~26 hours = this job is not
running** (or is switched off: `/opt/jahjah/SQL_LIVE_OFF`).

| Suite | Result | Seconds |
|---|---|---|
| `activity_log_record_history_tests` | PASS | 1.0 |
| `activity_log_tests` | PASS | 0.7 |
| `arabic_cut_tests` | PASS | 0.6 |
| `assembly_breakage_key_tests` | PASS | 1.1 |
| `assembly_close_return_key_tests` | PASS | 0.6 |
| `assembly_costing_tests` | PASS | 2.1 |
| `assembly_issue_more_parts_tests` | PASS | 1.5 |
| `assembly_items_cost_tests` | PASS | 0.8 |
| `assembly_location_read_tests` | PASS | 0.4 |
| `assembly_making_price_atomic_tests` | PASS | 0.7 |
| `assembly_rates_assembly_key_tests` | PASS | 0.9 |
| `assembly_schema_tests` | PASS | 1.4 |
| `book_price_without_price_key_tests` | PASS | 1.9 |
| `business_settings_keys_tests` | PASS | 0.4 |
| `cash_drawer_integrity_tests` | PASS | 2.1 |
| `cash_rate_today_tests` | PASS | 0.3 |
| `cash_refund_state_tests` | PASS | 1.2 |
| `cash_sale_sells_desk_draft_tests` | PASS | 0.8 |
| `cash_sessions_cash_sale_cheques_tests` | PASS | 1.0 |
| `cash_summary_blind_until_count_tests` | PASS | 0.4 |
| `catalog_identity_tests` | PASS | 1.3 |
| `catalog_supplier_tests` | PASS | 1.0 |
| `confirm_sales_order_draft_tests` | PASS | 0.8 |
| `consignee_bank_issued_po_lock_tests` | PASS | 0.5 |
| `corrected_receipt_trail_tests` | PASS | 0.4 |
| `credit_collections_returns_tests` | PASS | 1.3 |
| `credit_gate_and_holds_tests` | PASS | 1.8 |
| `customer_cheque_key_tests` | PASS | 0.5 |
| `customer_price_tier_gate_tests` | PASS | 0.3 |
| `d252_daily_syp_rate_tests` | PASS | 0.4 |
| `damage_grade_history_tests` | PASS | 0.5 |
| `data_status_current_tests` | PASS | 0.6 |
| `data_status_events_tests` | PASS | 0.2 |
| `dispatch_driver_capacity_tests` | PASS | 0.5 |
| `dispatch_left_before_count_tests` | PASS | 0.8 |
| `dispatch_plan_fleet_trail_tests` | PASS | 0.4 |
| `dispatch_stock_dock_keys_tests` | PASS | 0.3 |
| `dispatch_worksheet_damaged_line_tests` | PASS | 0.3 |
| `draft_save_rejudges_lines_tests` | PASS | 0.8 |
| `fx_cut_tests` | PASS | 1.0 |
| `imports_costs_tests` | PASS | 0.3 |
| `imports_landed_cost_tests` | PASS | 0.4 |
| `imports_milestones_tests` | PASS | 0.4 |
| `imports_shipments_tests` | PASS | 0.4 |
| `imports_value_lock_supplier_freeze_tests` | PASS | 0.4 |
| `inventory_receipt_transfer_tests` | PASS | 0.7 |
| `inventory_reorder_tests` | PASS | 0.3 |
| `inventory_stock_tests` | PASS | 0.4 |
| `items_linked_delete_every_caller_tests` | PASS | 0.3 |
| `items_never_reuse_deleted_id_tests` | PASS | 0.6 |
| `keep_author_on_update_tests` | PASS | 0.3 |
| `landed_cost_real_charges_tests` | PASS | 0.4 |
| `landed_value_true_up_tests` | PASS | 1.0 |
| `launch_import_items_customers_tests` | PASS | 0.7 |
| `launch_import_opening_stock_tests` | PASS | 0.5 |
| `launch_import_reversal_tests` | PASS | 0.9 |
| `launch_import_split_and_twins_tests` | PASS | 0.5 |
| `launch_import_tests` | PASS | 1.6 |
| `low_stock_request_variants_tests` | PASS | 0.3 |
| `maintenance_flag_unfinished_shipment_tests` | PASS | 0.5 |
| `maintenance_locations_tests` | PASS | 0.8 |
| `maintenance_queue_order_key_tests` | PASS | 0.5 |
| `member_roles_one_transaction_tests` | PASS | 0.3 |
| `members_page_tests` | PASS | 0.4 |
| `off_book_price_setting_key_tests` | PASS | 0.5 |
| `opening_stock_reversal_tests` | PASS | 0.7 |
| `operation_replays_tests` | PASS | 0.7 |
| `operation_replays_writers_only_tests` | PASS | 0.5 |
| `order_history_activity_tests` | PASS | 0.3 |
| `payment_application_acts_tests` | PASS | 0.8 |
| `payments_cheques_rules_tests` | PASS | 1.6 |
| `payment_terms_fixed_tests` | PASS | 0.5 |
| `payment_unapply_one_transaction_tests` | PASS | 0.5 |
| `permission_descriptions_tests` | PASS | 0.2 |
| `permission_system_tests` | PASS | 0.4 |
| `platform_access_fixes_tests` | PASS | 0.3 |
| `platform_minor_fixes_tests` | PASS | 0.2 |
| `po_add_payment_lock_tests` | PASS | 0.4 |
| `po_gates_tests` | PASS | 0.5 |
| `policy_permission_once_tests` | PASS | 0.3 |
| `po_payments_planned_rule_tests` | PASS | 0.4 |
| `po_received_by_sync_tests` | PASS | 0.7 |
| `po_save_lines_by_id_tests` | PASS | 1.0 |
| `po_schedule_one_transaction_tests` | PASS | 0.5 |
| `po_shipment_bridge_tests` | PASS | 0.3 |
| `procurement_tests` | PASS | 0.6 |
| `product_images_tests` | PASS | 0.3 |
| `purchase_approvers_read_and_decide_tests` | PASS | 1.1 |
| `purchase_order_3b_tests` | PASS | 0.4 |
| `purchase_order_payment_fail_closed_tests` | PASS | 0.5 |
| `purchase_order_payments_tests` | PASS | 0.3 |
| `purchase_order_payment_summaries_tests` | PASS | 0.8 |
| `purchase_order_variant_plan_tests` | PASS | 0.3 |
| `purchase_request_decision_note_tests` | PASS | 0.7 |
| `receipt_and_count_previews_tests` | PASS | 2.0 |
| `receipt_applies_shown_orders_tests` | PASS | 0.8 |
| `receipt_numbers_traceable_tests` | PASS | 0.5 |
| `receipt_reversal_tests` | PASS | 0.5 |
| `receipt_short_arrival_tests` | PASS | 0.6 |
| `receivables_paging_tests` | PASS | 10.0 |
| `receive_shipment_atomic_tests` | PASS | 0.6 |
| `receiving_pieces_per_unit_tests` | PASS | 0.7 |
| `receiving_po_open_quantity_tests` | PASS | 1.5 |
| `receiving_reconciliation_tests` | PASS | 0.9 |
| `receiving_sealed_markers_tests` | PASS | 0.5 |
| `receiving_verifier_fixes_tests` | PASS | 0.9 |
| `record_member_names_order_cashier_tests` | PASS | 0.6 |
| `record_member_names_tests` | PASS | 0.5 |
| `record_numbers_cs_rc_dn_tests` | PASS | 0.5 |
| `reference_data_tests` | PASS | 0.3 |
| `reports_tests` | PASS | 0.6 |
| `resolve_sale_prices_tests` | PASS | 3.3 |
| `return_maintenance_tests` | PASS | 1.0 |
| `return_refunds_tests` | PASS | 2.1 |
| `role_grants_audit_tests` | PASS | 0.2 |
| `role_keys_you_hold_tests` | PASS | 0.3 |
| `sale_price_book_page_tests` | PASS | 0.4 |
| `sale_price_ranges_discounts_tests` | PASS | 1.1 |
| `sale_price_ranges_tables_tests` | PASS | 0.3 |
| `sale_price_resolver_hidden_tier_tests` | PASS | 0.8 |
| `sales_credit_marks_trail_tests` | PASS | 0.9 |
| `sales_dispatch_as_of_tests` | PASS | 0.4 |
| `sales_dispatch_dock_pages_tests` | PASS | 0.4 |
| `sales_dispatch_tests` | PASS | 0.7 |
| `sales_invoice_aging_tests` | PASS | 1.1 |
| `sales_lines_refuse_inactive_items_tests` | PASS | 0.6 |
| `sales_order_numbers_never_lost_tests` | PASS | 0.3 |
| `sales_order_price_marks_tests` | PASS | 0.5 |
| `sales_order_sent_total_tests` | PASS | 0.5 |
| `sales_orders_page_settled_tests` | PASS | 1.3 |
| `sales_orders_page_tests` | PASS | 0.8 |
| `sales_orders_tests` | PASS | 0.7 |
| `sales_order_totals_tests` | PASS | 0.4 |
| `sales_payments_returns_tests` | PASS | 1.1 |
| `sales_retry_cancel_trail_tests` | PASS | 0.6 |
| `sales_returnable_orders_page_tests` | PASS | 1.3 |
| `sales_revisions_price_floor_tests` | PASS | 1.3 |
| `sales_tests` | PASS | 0.5 |
| `sealed_receipt_markers_tests` | PASS | 0.6 |
| `security_sweep_hardening_tests` | PASS | 0.3 |
| `security_sweep_s1_fixes_tests` | PASS | 0.2 |
| `sell_damaged_decision_tests` | PASS | 0.9 |
| `sell_damaged_lines_tests` | PASS | 0.5 |
| `sell_damaged_shelf_tests` | PASS | 0.5 |
| `seller_book_price_read_tests` | PASS | 0.4 |
| `sequence_access_tests` | PASS | 0.2 |
| `service_role_provisioning_grants_tests` | PASS | 0.2 |
| `shipment_document_path_tests` | PASS | 0.3 |
| `shipment_documents_shipment_key_tests` | PASS | 0.3 |
| `shipment_document_stored_file_tests` | PASS | 0.3 |
| `shipment_maintenance_tests` | PASS | 0.3 |
| `shipment_po_link_guard_tests` | PASS | 0.3 |
| `stock_adjustment_approval_tests` | PASS | 0.5 |
| `stock_count_counter_candidates_tests` | PASS | 0.2 |
| `stock_count_fixes_tests` | PASS | 0.6 |
| `stock_counts_inventory_key_tests` | PASS | 0.4 |
| `stock_count_tests` | PASS | 1.3 |
| `stock_moving_average_last_basis_tests` | PASS | 0.2 |
| `stock_reversal_zero_basis_tests` | PASS | 0.6 |
| `stock_set_aside_tests` | PASS | 0.4 |
| `stock_zero_basis_tests` | PASS | 0.2 |
| `supplier_bill_activity_trail_tests` | PASS | 0.6 |
| `supplier_bill_credit_by_po_tests` | PASS | 0.7 |
| `supplier_bill_decision_basis_tests` | PASS | 2.0 |
| `supplier_bills_tests` | PASS | 125.9 |
| `supplier_iban_invoice_key_tests` | PASS | 0.9 |
| `suppliers_crm_tests` | PASS | 1.0 |
| `sweep_guards_tests` | PASS | 0.9 |
| `temp_password_db_block_tests` | PASS | 0.3 |
| `temp_password_reissue_tests` | PASS | 0.3 |
| `tier_changes_append_only_tests` | PASS | 0.3 |
| `user_management_tests` | PASS | 0.4 |
| `user_roles_key_before_rank_tests` | PASS | 0.3 |
| `user_roles_own_or_admin_tests` | PASS | 0.3 |
| `variant_incoming_tests` | PASS | 0.7 |
| `variant_labels_active_flags_tests` | PASS | 0.3 |
| `variants_never_reuse_deleted_id_tests` | PASS | 0.8 |
| `write_guards_every_caller_tests` | PASS | 0.5 |

**Reading a FAIL.** A suite that passes in CI and fails here means live differs from what the
repository builds, or something left rows behind in the shared database — a cancelled E2E run is the
usual one (`docs/pitfalls/infra-vps.md`). Each suite's full output is on the box in
`/opt/jahjah/sql-live/work/` and is **never published**: it can carry live values.

Stop: `touch /opt/jahjah/SQL_LIVE_OFF` · registry: `docs/runbooks/automations.md`
