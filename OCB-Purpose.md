# Odoo Community Backports (OCB) Purpose

Odoo's policy can be seen as to keep current Odoo version "as is", fixes mostly goes is next version. The OCA backport some of them in OCB repository. 

Odoo's maintain its versions 4 years only, encouraging users to jump in new versions every year. OCB accept fixes and backports for a long time. OCB's versions receive patches and fixes as long as someone can dedicate work on it. Have a look on commits history for each version to see if it is maintained.



## References:

- https://www.odoo.com/forum/help-1/question/odoo-v8-vs-saas-6-vs-ocb-v8-what-s-the-difference-58606 for the time Odoo wasn't very stable
- https://odoo-community.org/groups/contributors-15/contributors-45694 "The future of OCB" on OCA list in 2016. See these emails:
  1. https://odoo-community.org/groups/contributors-15/contributors-45694
  1. https://odoo-community.org/groups/contributors-15/contributors-45695
  1. https://odoo-community.org/groups/contributors-15/contributors-45710
  1. https://odoo-community.org/groups/contributors-15/contributors-45949
  1. https://odoo-community.org/groups/contributors-15/contributors-46014
  1. https://odoo-community.org/groups/contributors-15/contributors-46104
  1. https://odoo-community.org/groups/contributors-15/contributors-46153
  1. https://odoo-community.org/groups/contributors-15/contributors-46946
  1. currently no backport of changes that could affects the migration procedure https://odoo-community.org/groups/contributors-15/contributors-46957
  1. https://odoo-community.org/groups/contributors-15/contributors-46959




# FAQ
- Can I fix bugs directly in OCB ?

OCB only accept changes if you submit your fix against the official version to prevent to be a fork in the end.
All updates must be submitted to the official odoo branch for adoption in the official odoo release before they can be considered for the OCB version.

- Do I need the Odoo CLA signed to submit a patch to OCB branches ?

No. But as you need to submit your patch upstream, Odoo SA will probably ask you to sign it. The OCA encourages you to carefully read this document, as it allows Odoo s.a. to relicense your contribution. Some important contributors from the OCA have signed that document because this eases the work of the core maintainers and the OCB maintainers.

- Does it contains backports ?
- Does it contains fixes that are not on same Odoo version, but on higher versions ?
- Does it maintains versions that are no more maintained by Odoo ?
- Why is it sometimes behind Odoo ? does it concern minor updates ?
- Why should we use OCB instead of Odoo nightly ?
- How to use OCB ?
See Odoo documentation about installing from source. Use git clone and update frequently.