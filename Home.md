This project aims to make the Happychat client embeddable in any environment.

First targets: Calypso (dotcom setup), and [WooCommerce.com](https://woocommerce.com/my-account/create-a-ticket/) (dotorg setup).

Component | dotcom | dotorg | Current happychat-client 
--- | --- | --- | ---
UI ([see](https://github.com/Automattic/happychat/issues/333#issuecomment-301710286)) | Chat-in-sidebar and panel mode | Panel mode  | Panel mode
CSS ([see](https://calypsop2.wordpress.com/2017/06/20/calypsowp-admin-isomorphic-extensions/)) | Integrated with Calypso | TBD - Namespace it to avoid conflicts? | -
HTML Node (where to render?)  | Given through React | TBD - provided by the user at config / use a floating buble? | Given through API Happychat.renderTo( node ) / Widget, shortcode to embed in pages, posts?
Distribution ([see](https://calypsop2.wordpress.com/2017/06/20/calypsowp-admin-isomorphic-extensions/))  | As it is / As a extension | As a plugin (generated from Calypso?) | JS Bundle
Show if | Paying dotcom customer | Paying woocommerce customer | - 
Bootstrap | React and Redux is given | Bootstrap React and Redux | Bootstrap React and Redux
Authentication | Relies on Calypso (token through cookie) | Oauth. Users log in with WP.com credentials. After that a token is available in the usermeta field `wp_woocommerce_wpcom_signin_access_token`. [See](https://a8c.slack.com/archives/C4E0DVDB2/p1498673767353928) I needed to whitelist `woocommerce.dev` in the oauth app. Will do the same for `staging` and `production`. | Oauth 
State: user | From a existing Calypso selector | From a wpcom request | From a wpcom request
i18n ([see](https://teamlunap2.wordpress.com/2017/02/27/wip-create-a-plugin-interface/#comment-1092)) | i18n project, server side | TBD | TBD
User events | Middleware | - | Using the API.
