# Intro

At the moment, user-facing Happychat works in Calypso (a dotcom setup). This project aims to make the user-facing Happychat embeddable in other environments.

First target: [WooCommerce.com](https://woocommerce.com/my-account/create-a-ticket/)

## Interaction

In dotcom:

* The main flow:
  * User visits /help/contact, which is a permanent URL.
  * User interacts with the form and, if the necessary conditions apply, a chat is open.
    * Necessary conditions: the user is a paying customer + there is some happychat operator with capacity. These are not configurable.
    * If conditions aren't met, the same form shows other things and the user is able to send a support ticket with will be responded by email.
* There are other interactions that open a chat, like in Jetpack paid plans page 
* There are two modes: panel & chat-in-sidebar. They are chosen depending on the browser viewport and other considerations.

In dotorg:

* The main flow:
  * User visits a post/page that contains a form, wich will be included in that page with a shortcode (a gutenberg block in the future!).
  * The form is shown if necessary conditions apply. Questions:
    * what to show if the conditions aren't met?
    * how to define the conditions (like only show it for paying woocommerce customers) in a way that is not dependent on the host?
  * After the user interacts with the form, a new chat is instantiated and the experience is the same like the current one in Calypso from the point of view of the user.
* The above assumes we want the chat to be started form the front-end/theme, not the backend.
* Use only panel mode. See 333-gh-happychat

## Task list

Map of the knowns/unknowns at the moment.

Component | dotcom (Calypso)| dotorg (woocommerce.com)
--- | --- | ---
API/Protocol updates | -- | How we do them across different products (Calypso, WC.com, Woo & JP core plugins)
UI mode (see 333-gh-happychat) | Chat-in-sidebar & panel mode. | Panel mode.
CSS/JS bundle, see p4TIVU-723-p2 | Integrated with Calypso. | TBD - We will need to extract/refactor how things are in Calypso to avoid an enormous bundle with unnecessary dependencies.
HTML Node  | Given through React | Given through [Happychat.renderTo( node )](https://github.com/Automattic/happychat-client/blob/master/src/api.js#L18). The current demo use the <body> tag itself. Is there a common node every theme have?
Distribution (see p4TIVU-723-p2)  | Embedded in the Redux/React structure. | As a plugin. One idea to maintain a single codebase is to generate it from Calypso. Convert it to a Calypso extension may help?
Show if | Paying dotcom customer. | Paying woocommerce customer.
Environment | React and Redux is provided. | Needs to bootstrap React and Redux.
Redux state | From a existing Calypso selector | From a wpcom request
Maintain state accross page navigation | Single Page App | TBD - Mechanism that uses the localStorage? Or maybe just alert the user that if he navigates away, the chat will be ended.
Authentication | Relies on Calypso (token through cookie). | Oauth. In woocommerce.com users log in with WP.com credentials. After that a token is available in the usermeta field `wp_woocommerce_wpcom_signin_access_token`. See p1498673767353928-slack-team-alpha I needed to whitelist `woocommerce.dev` in the oauth app. Will do the same for `staging` and `production`. Jetpack logged-out users, see p7OimR-m0-p2 (#comment-377).
i18n, see p7rd6c-Ie-p2 (#comment-1092) | i18n project, server side | TBD
Send user events to HUD | Through middleware | TBD
