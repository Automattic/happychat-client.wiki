This project aims to make the Happychat client embeddable in any environment.

First targets: Calypso (dotcom setup), and [WooCommerce.com](https://woocommerce.com/my-account/create-a-ticket/) (dotorg setup).

Component | dotcom | dotorg | Current happychat-client 
--- | --- | --- | ---
State: user | From a existing Calypso selector | From a wpcom request | From a wpcom request
UI | Chat-in-sidebar and panel mode | Panel mode ([see](https://github.com/Automattic/happychat/issues/333#issuecomment-301710286)) | Panel mode
Distribution | As it is / As a extension | As a plugin | JS Bundle
Authentication | Relies on Calypso (token through cookie) | TBD | Oauth 
i18n | i18n project, server side | TBD | TBD
Show if | Paying dotcom customer | Paying woocommerce customer | - 
Bootstrap | React and Redux is given | Bootstrap React and Redux | Bootstrap React and Redux