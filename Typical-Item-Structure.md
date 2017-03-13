<!--
parent: "Theme Toolkit"
tags:
    - "Theme Toolkit: Item Structure"
-->

> A skeleton item to help you understand how TAO's item HTML is typically structured.

```html
    <div class="qti-item">
        <div class="qti-interaction qti-blockInteraction qti-associateInteraction">
            <div class="qti-prompt-container">
                <p class="qti-prompt">Prompt</p>
            </div>

            <div class="order-interaction-area">

                <ul class="choice-area">
                    <li class="qti-choice">Choice in choice area</li>
                </ul>

                <ul class="result-area">
                    <li class="qti-choice">Choice in result area</li>
                </ul>

            </div>
        </div>



        <div class="qti-interaction qti-blockInteraction qti-orderInteraction">

            <div class="qti-prompt-container">
                <p class="qti-prompt">Prompt</p>
            </div>

            <div class="order-interaction-area">

                <ul class="choice-area">
                    <li class="qti-choice">Choice in choice area</li>
                </ul>

                <ul class="result-area">
                    <li class="qti-choice">Choice in result area</li>
                </ul>

            </div>
        </div>
    </div>
```
