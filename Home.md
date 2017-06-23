This project aims to make the Happychat client embeddable in any environment. First targets: Calypso (dotcom setup), and WooCommerce.com (dotorg setup).

Component | dotcom | dotorg | Current happychat-client 
--- | --- | --- | ---
State: user | From a existing Calypso selector | From a wpcom request | From a wpcom request
UI | Chat-in-sidebar and panel mode | Start with panel mode ([see](https://github.com/Automattic/happychat/issues/333#issuecomment-301710286)) | Panel mode
Distribution | As it is / As a extension | As a plugin | JS Bundle
Authentication | Relies on Calypso (token through cookie) | TBD | Oauth 
i18n | i18n project, server side | TBD | TBD

