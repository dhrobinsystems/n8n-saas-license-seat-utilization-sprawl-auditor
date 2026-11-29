# Sample Output (`SANDBOX_MODE=true` with Fixture Records)

Sanitized output emitted at `Finalize Seat Sprawl Audit Report` during a sandbox test run:

```json
{
  "run_id": "sprawl_2026-11-29T07-00-00-000Z",
  "generated_at": "2026-11-29T07:00:01.410Z",
  "sandbox_mode": true,
  "mode": "SANDBOX_MODE",
  "status": "COMPLETED",
  "dry_run_only": true,
  "downgrade_webhook_dispatched": false,
  "imminent_renewals_count": 1,
  "summary": {
    "currency": "USD",
    "total_billed_seats": 3,
    "total_inactive_over_threshold": 2,
    "downgrade_candidates_count": 2,
    "potential_monthly_savings": 224,
    "potential_annual_savings": 2688
  },
  "platform_breakdown": {
    "hubspot": {
      "platform": "hubspot",
      "enabled": true,
      "seat_monthly_cost": 90,
      "renewal_date": "2027-01-05",
      "days_until_renewal": 37,
      "renewal_alert_imminent": true,
      "total_billed_seats": 2,
      "active_seats": 1,
      "inactive_over_threshold_seats": 1,
      "never_logged_in_seats": 0,
      "potential_monthly_savings": 90,
      "potential_annual_savings": 1080
    },
    "gong": {
      "platform": "gong",
      "enabled": false,
      "seat_monthly_cost": 130,
      "renewal_date": null,
      "days_until_renewal": null,
      "renewal_alert_imminent": false,
      "total_billed_seats": 1,
      "active_seats": 0,
      "inactive_over_threshold_seats": 1,
      "never_logged_in_seats": 1,
      "potential_monthly_savings": 134,
      "potential_annual_savings": 1608
    }
  },
  "downgrade_candidates": [
    {
      "platform": "hubspot",
      "user_email": "zzz_test_idle@example.invalid",
      "user_name": "zzz_TEST_Idle_User",
      "role": "sales_rep",
      "license_active": true,
      "last_active_iso": "2026-08-01T10:00:00.000Z",
      "days_since_login": 120,
      "inactive_threshold_days": 30,
      "flag_for_downgrade": true,
      "downgrade_reason": "INACTIVE_120D_GT_30D",
      "monthly_cost": 90,
      "renewal_alert_imminent": true,
      "days_until_renewal": 37
    }
  ],
  "errors": [],
  "should_notify_slack": false,
  "slack_posted": false
}