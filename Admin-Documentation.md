# Admin Documentation
Admin is accessible at domain.tld/Admin controller.

## Content
* [Portal pages](https://github.com/moravianlibrary/VuFind-2.x/wiki/Admin-Documentation#portal-pages)
* [Permissions Manager](https://github.com/moravianlibrary/VuFind-2.x/wiki/Admin-Documentation#permissions-manager)

## Portal pages
Portal pages is simple CMS(Content Management System) for VuFind 2.x. It uses DB table _portal_pages_ in MySQL _vufind_ database to store its data.

![Portal pages DB table](https://cpk-front.mzk.cz/portal-pages-db-table.png)

The whole frontend is in KISS(Keep it simple, stupid) google style.

This CMS allows privileged user to create and edit pages accessible on /Portal/Page/pretty-url route.

### Features
* set page published/unpublished
* create pages in different languages (and also only for selected languages)
* pick a placement of link anchor (e.g. in footer)
* pick a position of link anchor (e.g. left|middle|right)
* set order priority (to order links in frontend view)
* determine when was made the last editation
* determine what user made the last editation
* uses text-processor-like content editation (TinyMCE plugin)

**Permissions Note**: only users with "CPK" major permission are able to access portal pages manager.

## Permissions manager
Permissions manager is a frontend tool to manage users permissions (adding|editing|removing users with permissions).

Permission is meant to be a value of _major_ column in _user_card_ table interconnected with _user_ table by _user_id_.

**Permissions Note**: only users with "CPK" major permission are able to access Permissions manager.


