# Commits Message Guidelines

## What's a good commit?

A good commit is one that provides a lot of information in very few words. The information we are looking to share are: Author, type of change, task id, module and a (very) brief description of what was done

## Template

A good commit looks like this
<code>[TYPE_OF_CHANGE][TASK_ID] custom_module_name: brief description</code>
Example:
<code>[ADD][1111111] client_custom_module: Add new fields on invoices</code>

## Type of changes

Here is a non-exhaustive list of changes types

<ol>
    <li>[ADD]: New feature added</li>
    <li>[IMP]: Improved a module/feature</li>
    <li>[FIX]: Fixed a module/feature</li>
    <li>[UPG]: Upgraded a module/feature</li>
    <li>[TYPO]: Fixed a typo</li>
    <li>[TEST]: Add/Improve/Fixe a unit test</li>
    <li>[MERGE]</li>
</ol>

## Rules

These are the most important rules, if you don't follow them... We do not forgive.

<ol>
    <li>Rule #1: Squash your commits!</li>
    <li>Rule #2: Meaningful messages. No useless messages such as 'commit', 'test', 'hello'</li>
    <li>Rule #3: One commit per feature</li>
</ol>