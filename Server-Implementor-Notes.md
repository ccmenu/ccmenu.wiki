If you are implementing a CI server, please consider providing build information in the _cctray_ format, described in [Multiple Project Summary Reporting Standard](https://github.com/erikdoe/ccmenu/wiki/Multiple-Project-Summary-Reporting-Standard). This will make your server compatible with CCMenu.

The "standard" leaves some open questions. If in doubt, please:
* Provide times with a timezone, ideally in ISO8601 format with Zulu/GMT time marker.
* Use `unknown` status for all status values not mentioned in the standard.
* If you support authentication, please respond with `401 Not Authorized` and a `WWW-Authenticate` header to feed requests without authorization headers. Do not require cookies, and do not redirect to HTML forms.

If you would like your server to be mentioned on the [Supported Servers](https://github.com/erikdoe/ccmenu/wiki/Supported-Servers) page, please send me (erik@doernenburg.com) an email with the relevant details. If you are offering a cloud hosted (SaaS) server you must include a link to installation instructions.