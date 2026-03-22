---
title: data-takip methodology
aliases:
  - Dava Takip Methodology
tags:
  - project/dava-takip
  - methodology
---
# Methodology

Tags: #project/dava-takip #methodology #data-takip-methodology

## Core Idea

The purpose of `data-takip` is to structure open legal data so it becomes easier to track, understand, and connect over time.

The method is designed to support two kinds of reading at once:

- close reading of a single point of data, such as one person, one accusation, one event, one law article, or one relationship
- wide reading of the larger picture across people, institutions, events, and longer time horizons

## Working Principle

The project does not begin by publishing raw source material as-is. It begins by converting that material into a consistent structure.

The goal is to preserve legal nuance while making the information easier to navigate, compare, and reuse. This means separating claims, evidence, defense, legal articles, event references, and related actors instead of collapsing them into one long narrative.

## Main Workflow

1. Collect open legal material from publicly available sources.
2. Extract the important units from that material.
3. Rewrite those units into a strict editorial format.
4. Check and complete the draft unit by unit.
5. Import the structured text into the system.
6. Store each part in a way that can be linked, searched, and reused.
7. Publish the result in views that make both detail and pattern visible.

## Core Content Units

The methodology appears to revolve around a small number of repeatable units:

- cases
- people
- actions or events
- accusations
- legal articles
- relationships between people
- summaries written for public understanding

These units are meant to stay separate enough to be recombined later in different outputs.

## Standard Formats

The imported source note [[Projects/dava-takip/Dava Takibi Formati]] suggests three core input formats:

- an event format built around summary, involved people, and relationships
- a profile-card format built around identity, prosecution claims, event references, legal articles, evidence, defense, and related people
- an indictment-stage profile-card variant that keeps the same structure even when the defense is not yet available

This is important because the format is doing more than presentation work. It acts as the shared structure between research, writing, parsing, and publishing.

## Editorial Rules

Based on the note, the project content, and the saved outputs, the methodology seems to follow these rules:

- separate allegation from evidence and defense
- keep each accusation as its own unit
- keep event references explicit
- treat related people carefully and use claim language where needed
- prefer consistency over improvisation so the same source material can feed multiple outputs
- allow the larger pattern to emerge from many small, structured entries rather than from one master summary

## Role of AI Assistance

AI appears to be used as a checking and completion layer, not as the primary structure.

The observed pattern is:

- draft content in the standard format
- send individual accusation blocks for review or completion
- merge the improved pieces back into the structured draft

This keeps the method grounded in a human-defined schema instead of letting the structure drift from prompt to prompt.

## Expected Outputs

When the method works well, the same source material can produce several useful outputs:

- readable case overviews
- structured person pages
- event summaries
- relationship views
- legal-article views
- timeline or pattern-based understanding across cases

## Why This Matters

Open legal information is often public but still hard to understand. It is scattered, repetitive, and difficult to hold together over time.

This methodology tries to solve that by turning legal material into a structured public knowledge system. The value is not only better summaries. The value is making it possible to move back and forth between a single fact and the wider legal picture without losing context.
