create dynamic contents like tab navigate, slide show, contents scrolling, ...
* css-based implementations in preparation for JavaScript errors.
* multiple display for elements group by one function.

# Options
|Property|Value|Default|Purpose|
|---|---|---|---|
|tab|selector|.tab-i|
|button|selector||
|type|plain, modern, order|modern|
|timer|seconds||automatic change time to next entry|
|text-prev|text||
|text-page|text||
|text-next|text||
|touch-all|Boolean||using the tab wrapper to responsible target for touch.

## Modern Type
|Property|Value|Default|Purpose|
|---|---|---|---|
|animate|fade, left, right, ...|fade|name of keyframes|
|animate-duration|Seconds|0.5||
|animate-prefix-class|String|tab-ani-|Class Prefix|
|animate-show-class|String|tab_show|Class|
|animate-hide-class|String|tab_hide|Class|

## Order Type
|Property|Value|Default|Purpose|
|---|---|---|---|
|order|Number|||
|order-index|Number|half of entries|real index|
|order-class-prefix|String|order|Class Prefix|
# HTML Side
## use option as a attribute
property name must starts with `data-tab-`
that's all.

    <tag data-tab="selector for entries">

# Script Side
    <script>
    js(selector).tab({
        'tab': 'selector for entries'
    });
    </script>