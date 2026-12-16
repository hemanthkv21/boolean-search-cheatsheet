# 1. The Basics

## AND makes results smaller

```text
recruiter AND sourcing
```

Plain English: The profile must mention both recruiter and sourcing.

Use AND for must-haves. Each AND removes people, so do not add too many.

## OR makes results bigger

```text
recruiter OR "talent acquisition"
```

Plain English: Either wording is okay.

Use OR for title variants and skill synonyms. This is how you avoid missing good people who use different words.

## NOT removes results

```text
recruiter NOT intern
```

Plain English: Find recruiters, but leave out profiles that mention intern.

Use NOT carefully. A senior recruiter may mention mentoring interns and get removed by mistake.

## Quotes keep words together

```text
"talent acquisition"
```

Without quotes, the tool may find talent in one place and acquisition in another. Quotes keep the phrase together.

## Parentheses group choices

```text
(recruiter OR "talent acquisition") AND (Toronto OR GTA)
```

Plain English: One title choice, and one location choice.

Think of parentheses as shopping bags. Pick one item from each bag.

## A simple recipe

Most good searches have three bags:

```text
(title OR title variant) AND (skill OR synonym) AND (location OR nearby area)
```

Example:

```text
("software engineer" OR developer) AND (Java OR Kotlin) AND (Toronto OR GTA)
```

## Common beginner mistake

Writing this:

```text
recruiter AND "talent acquisition" AND sourcer AND Toronto AND Canada
```

This asks for every word at once. Very few profiles will match. Use OR inside each bag, and AND between bags.
