<!--
    Copyright: Ankitects Pty Ltd and contributors
    License: GNU AGPL, version 3 or later; http://www.gnu.org/licenses/agpl.html
-->
<div
    class="setting-title"
    on:click
    on:keydown={(e) => {
        if (e.code === "Enter" || e.code === "Space") {
            e.currentTarget.click();
        }
    }}
    role="button"
    tabindex="0"
>
    <slot />
</div>

<style lang="scss">
    .setting-title {
        cursor: help;
        &:hover {
            text-decoration: underline dotted var(--fg-subtle);
        }
    }
</style>
