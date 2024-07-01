Odoo's policy can be seen as to keep current Odoo version "as is", fixes mostly go in the next version. The OCA backports some of them in the OCB repository. 

Odoo maintains its versions for only 4 years, encouraging users to jump in new versions every year. OCB accept fixes and backports for a longer time. OCB's versions receive patches and fixes as long as someone can dedicate work on it. Have a look on commits history for each version to see if it is maintained.

## Adding something
Proposed PR must not create incompatibilities with Odoo (defined as: does a change allow the creation of community modules that are compatible with OCB but not with Odoo or the other way around).

## References:

- 2016 [The future of OCB](https://odoo-community.org/groups/contributors-15/contributors-45694) on OCA mailing list. See these emails:
  1. https://odoo-community.org/groups/contributors-15/contributors-45694
  1. https://odoo-community.org/groups/contributors-15/contributors-45695
  1. https://odoo-community.org/groups/contributors-15/contributors-45710
  1. https://odoo-community.org/groups/contributors-15/contributors-45949
  1. https://odoo-community.org/groups/contributors-15/contributors-46014
  1. https://odoo-community.org/groups/contributors-15/contributors-46104
  1. https://odoo-community.org/groups/contributors-15/contributors-46153
  1. https://odoo-community.org/groups/contributors-15/contributors-46946
  1. [currently, OCB doesn't accept backport of changes that could affects the migration procedure](https://odoo-community.org/groups/contributors-15/contributors-46957)
  1. https://odoo-community.org/groups/contributors-15/contributors-46959
- 2014 [Odoo v8 vs. saas-6 vs. OCB v8: What's the difference?](https://www.odoo.com/forum/help-1/question/odoo-v8-vs-saas-6-vs-ocb-v8-what-s-the-difference-58606) on Odoo forum, for the time Odoo wasn't very stable

