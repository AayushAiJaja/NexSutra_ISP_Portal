# Portal scope

## Confirmed decisions

- Each ISP operates its own NexSutra deployment.
- ISP operators monitor and manage camera services.
- ISP operators have no access to live feeds, recordings, snapshots or media access tokens through the portal.
- Subscriber viewing remains a separate experience.

## Proposed pilot workflows

1. Inspect service and device health.
2. Find a subscriber and inspect service status.
3. Assign or remove a camera or gateway from a subscriber using an authorized backend operation.
4. Activate or suspend a camera service where supported.
5. Review the audit trail for changes.

## Security and ownership

The backend must authenticate operators, authorize every operation and record changes. Avoid exposing camera credentials or media endpoints in portal responses. Scope data to the ISP deployment and apply least privilege to operator roles.

Software deployment and maintenance are outside the initial portal scope. Their future integration requires a separate decision and authorization model.
