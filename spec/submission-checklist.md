# Submission Checklist: `dbcatalog` URN Namespace

For the [registration template](registration-template.md) and the [specification](dbcatalog-v1-urn.md).

## Done

- [x] Applicant confirms that the `dbcatalog` namespace identifier is available. This is an applicant confirmation, not proof of registration.
- [x] RFC 8141 Appendix A registration template completed, to the extent that information is available.

## To do

- [ ] Replace the postal address placeholder in the registrant details of the template. RFC 8141 asks for the name and address of the registering organization.
- [ ] Set the date in the template to the day the request is sent.
- [ ] Publish this revision of the specification at <https://www.schemacrawler.com/dbcatalog-urn.html>, and check it there.
- [ ] Check that the published specification matches the registration text.
- [ ] Submit for community and designated-expert review, and address the feedback.
- [ ] When the review is complete, change the version from `v0` to `v1`.

## Design considerations for review

- Whether reviewers accept that local identifiers, with the scope `*`, use the `urn:dbcatalog:` syntax although they are not considered URNs.
- Whether reviewers accept that overloaded routines have no URN where metadata cannot tell them apart.
