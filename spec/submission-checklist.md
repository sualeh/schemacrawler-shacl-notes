# Submission Checklist: `dbcatalog` URN Namespace

For the [registration template](registration-template.md) and the [specification](dbcatalog-v1-urn.md).

## Done

- [x] Applicant confirms that the `dbcatalog` namespace identifier is available. This is an applicant confirmation, not proof of registration.
- [x] RFC 8141 Appendix A registration template completed, to the extent that information is available.

## To do

- [ ] Add a postal address to the registrant details, if wanted. The website and email address are given.
- [ ] Set the date in the template to the day the request is sent.
- [ ] Publish this revision of the specification at <https://www.schemacrawler.com/dbcatalog-urn.html>, and check it there.
- [ ] Check that the published specification matches the registration text.
- [ ] Submit for community and designated-expert review, and address the feedback.
- [ ] When the review is complete, change the version from `v0` to `v1`.

## Design considerations for review

- Whether reviewers accept that local identifiers, with the scope `*`, use the `urn:dbcatalog:` syntax although they are not considered URNs.
- How to document or handle collisions where metadata cannot distinguish two objects.
- Whether DNS-based scope assigners need a more explicit allocation policy.
