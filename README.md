# Graph Card Built-in Collections

This repository hosts all 218 public built-in collections for Graph Card, including their image files. Supported languages and sources vary by collection.

To import a collection, open **My Collections → Import → Link** in Graph Card and paste the GitHub URL for its `collection.json` file.

When updating a collection, keep its collection ID and existing card IDs stable, and update `contentVersion`.

For language data sources and coverage, see the [Graph Card source documentation](https://github.com/marcvs745/memory-card/tree/f261623/content/languages). Collection descriptions and cards include source credits.

## Editorial maintenance

This repository is the authoritative distribution source. The Graph Card app keeps discovery metadata and downloads collection content and hash-verified images from here; it does not ship a second copy of the cards.

`description` remains the learner-facing explanation. `summary` is a separate, single-line meaning clue used by the system and quizzes, not visible card-view copy. Keep it within 160 UTF-16 code units and avoid the answer title and revealing answer aliases. Provide `summary` on the base card and in each of the four existing locale translations (`ko`, `en-US`, `ja`, `zh-TW`); the base value matches Korean. Do not rewrite descriptions just to add clues.

The 2026-11-08 editorial update adds clues throughout the catalogue and limits description changes to the 137 IDs recorded in [the description target list](tools/editorial-description-targets.json). IDs, titles, relationships, source credits, images and all other descriptions are preserved.

Run `python3 tools/verify_editorial.py` for coverage and title checks. Before publishing this update, run `python3 tools/verify_editorial.py --baseline-ref 13d9693989c9ba9d52ddb88a5bd0a5a6da7c1443` to additionally verify the exact description scope and preserve other content and image bytes. Automated structural checks do not constitute independent linguistic or educator review.

[Japanese kanji scope, readings and attribution](editorial/japanese-kanji.md)

## Catalogue

| Collection | Cards | Source file |
| --- | ---: | --- |
| English–Latin Etymology · 1,000 Roots | 5000 | [collection.json](collections/en-latin-etymology/collection.json) |
| 한국어 · 초급 | 800 | [collection.json](collections/ko-vocabulary-beginner/collection.json) |
| 한국어 · 중급 | 1600 | [collection.json](collections/ko-vocabulary-intermediate/collection.json) |
| 한국어 · 고급 | 3200 | [collection.json](collections/ko-vocabulary-advanced/collection.json) |
| 한국어 · 회화 | 3000 | [collection.json](collections/ko-vocabulary-conversation/collection.json) |
| 한국어 · 학술 | 6000 | [collection.json](collections/ko-vocabulary-academic/collection.json) |
| Beginner English vocabulary | 800 | [collection.json](collections/en-renewal-beginner/collection.json) |
| Intermediate English vocabulary | 1600 | [collection.json](collections/en-renewal-intermediate/collection.json) |
| Advanced English vocabulary | 3200 | [collection.json](collections/en-renewal-advanced/collection.json) |
| English conversation vocabulary | 3000 | [collection.json](collections/en-renewal-conversation/collection.json) |
| Academic English vocabulary | 6000 | [collection.json](collections/en-renewal-academic/collection.json) |
| Elementary English · Korean curriculum · 800 words | 800 | [collection.json](collections/en-school-elementary/collection.json) |
| Secondary English · Korean common curriculum · 1,200 words | 1200 | [collection.json](collections/en-school-secondary/collection.json) |
| Extended high school English · Korean curriculum · 1,000 words | 1000 | [collection.json](collections/en-school-high/collection.json) |
| English conversation foundations · NGSL general vocabulary | 2809 | [collection.json](collections/en-general-core/collection.json) |
| English TOEIC · TSL extended vocabulary | 1250 | [collection.json](collections/en-toeic-tsl/collection.json) |
| English academic vocabulary · TOEFL and IELTS | 957 | [collection.json](collections/en-academic-nawl/collection.json) |
| English · Phrasal verbs | 457 | [collection.json](collections/en-phrasal-verbs/collection.json) |
| English · Literary expressions and narrative techniques | 40 | [collection.json](collections/en-literary-expressions/collection.json) |
| Beginner Japanese · vocabulary and kanji | 1223 | [collection.json](collections/ja-renewal-beginner/collection.json) |
| Intermediate Japanese · vocabulary and kanji | 2508 | [collection.json](collections/ja-renewal-intermediate/collection.json) |
| Advanced Japanese · vocabulary and kanji | 4573 | [collection.json](collections/ja-renewal-advanced/collection.json) |
| Japanese conversation · vocabulary and kanji | 4086 | [collection.json](collections/ja-renewal-conversation/collection.json) |
| Academic Japanese · vocabulary and kanji | 7556 | [collection.json](collections/ja-renewal-academic/collection.json) |
| Japanese reading vocabulary · 1 · newspaper frequency 1–10 | 4909 | [collection.json](collections/ja-priority-1/collection.json) |
| Japanese Reading Vocabulary · 2 · Newspaper Frequency 11–25 | 6961 | [collection.json](collections/ja-priority-2/collection.json) |
| Japanese Reading Vocabulary · 3 · Newspaper Frequency 26–48 | 3280 | [collection.json](collections/ja-priority-3/collection.json) |
| Japanese reading vocabulary · Common usage · No newspaper rank | 7499 | [collection.json](collections/ja-common-unranked/collection.json) |
| Japanese · Beginner conversation · Everyday tasks | 24 | [collection.json](collections/ja-conversation-beginner/collection.json) |
| Japanese · Intermediate conversation · Explanation and discussion | 24 | [collection.json](collections/ja-conversation-intermediate/collection.json) |
| Japanese · Beginner patterns · Verbs and particles | 22 | [collection.json](collections/ja-particles-beginner/collection.json) |
| Japanese · Intermediate patterns · Verbs and particles | 16 | [collection.json](collections/ja-particles-intermediate/collection.json) |
| Japanese · Advanced reading · Literary narration | 12 | [collection.json](collections/ja-reading-advanced/collection.json) |
| Japanese · Intermediate exam reading · Information and conditions | 8 | [collection.json](collections/ja-exam-intermediate/collection.json) |
| Japanese · Advanced exam reading · Claims and inference | 8 | [collection.json](collections/ja-exam-advanced/collection.json) |
| Taiwanese Mandarin · Beginner · vocabulary and Hanzi | 1,391 | [collection.json](collections/zh-tw-mandarin-beginner/collection.json) |
| Taiwanese Mandarin · Intermediate · vocabulary and Hanzi | 2,688 | [collection.json](collections/zh-tw-mandarin-intermediate/collection.json) |
| Taiwanese Mandarin · Advanced · vocabulary and Hanzi | 4,531 | [collection.json](collections/zh-tw-mandarin-advanced/collection.json) |
| Taiwanese Mandarin · Conversation · vocabulary and Hanzi | 4,416 | [collection.json](collections/zh-tw-mandarin-conversation/collection.json) |
| Taiwanese Mandarin · Academic · vocabulary and Hanzi | 7,584 | [collection.json](collections/zh-tw-mandarin-academic/collection.json) |
| Chinese · HSK 2.0 Level 1 additional vocabulary · English meanings | 150 | [collection.json](collections/zh-hsk2-level-1/collection.json) |
| Chinese · HSK 2.0 Level 2 additional vocabulary · English definitions | 147 | [collection.json](collections/zh-hsk2-level-2/collection.json) |
| Chinese · HSK 2.0 Level 3 additional vocabulary · English definitions | 298 | [collection.json](collections/zh-hsk2-level-3/collection.json) |
| Chinese · HSK 2.0 Level 4 additional vocabulary · English meanings | 598 | [collection.json](collections/zh-hsk2-level-4/collection.json) |
| Chinese · HSK 2.0 level 5 additional vocabulary · English meanings | 1298 | [collection.json](collections/zh-hsk2-level-5/collection.json) |
| Chinese · HSK 2.0 Level 6 additional vocabulary · English definitions | 2500 | [collection.json](collections/zh-hsk2-level-6/collection.json) |
| Chinese · Colloquial expressions · English meanings | 105 | [collection.json](collections/zh-conversation-colloquial/collection.json) |
| Chinese · Literary and idiom reading vocabulary · English definitions | 315 | [collection.json](collections/zh-literary-reading/collection.json) |
| Chinese · Prepositions and coverbs · English meanings | 80 | [collection.json](collections/zh-prepositions-coverbs/collection.json) |
| Korean · communication-topic vocabulary | 1718 | [collection.json](collections/ko-krdict-conversation/collection.json) |
| Korean · Literature vocabulary | 189 | [collection.json](collections/ko-krdict-literature/collection.json) |
| Korean · particles, endings, and auxiliaries | 715 | [collection.json](collections/ko-krdict-grammar/collection.json) |
| Korean learner vocabulary · Beginner (2003 A) | 923 | [collection.json](collections/ko-nikl2003-a/collection.json) |
| Korean Vocabulary for Learners · Intermediate (B) | 1975 | [collection.json](collections/ko-nikl2003-b/collection.json) |
| Korean learner vocabulary · Advanced (2003 C) | 2726 | [collection.json](collections/ko-nikl2003-c/collection.json) |
| Hanja · Basic radicals 214 | 214 | [collection.json](collections/hanja-radicals/collection.json) |
| Hanja · Beginner 500 | 500 | [collection.json](collections/hanja-beginner/collection.json) |
| Hanja · Intermediate 700 | 700 | [collection.json](collections/hanja-intermediate/collection.json) |
| Hanja · Advanced 600 | 600 | [collection.json](collections/hanja-advanced/collection.json) |
| Mathematics · Symbols | 32 | [collection.json](collections/math-symbols/collection.json) |
| Mathematics · Numbers and operations | 25 | [collection.json](collections/math-numbers/collection.json) |
| Mathematics · Algebra and equations | 35 | [collection.json](collections/math-algebra/collection.json) |
| Mathematics · Functions and graphs | 22 | [collection.json](collections/math-functions/collection.json) |
| Mathematics · Geometry and measurement | 24 | [collection.json](collections/math-geometry/collection.json) |
| Mathematics · Probability and statistics | 24 | [collection.json](collections/math-statistics/collection.json) |
| Mathematics · Calculus | 22 | [collection.json](collections/math-calculus/collection.json) |
| Physics · Physical Quantities and Measurement | 18 | [collection.json](collections/physics-measurement/collection.json) |
| Physics · Motion and Forces | 18 | [collection.json](collections/physics-mechanics/collection.json) |
| Physics · Energy and Momentum | 18 | [collection.json](collections/physics-energy/collection.json) |
| Physics · Rotation and Gravitation | 18 | [collection.json](collections/physics-rotation/collection.json) |
| Physics · Oscillations and Waves | 18 | [collection.json](collections/physics-waves/collection.json) |
| Physics · Heat and Thermodynamics | 18 | [collection.json](collections/physics-thermodynamics/collection.json) |
| Physics · Electricity and magnetism | 18 | [collection.json](collections/physics-electromagnetism/collection.json) |
| Physics · Light and optics | 18 | [collection.json](collections/physics-optics/collection.json) |
| Physics · Introduction to modern physics | 19 | [collection.json](collections/physics-modern/collection.json) |
| Chemistry · Matter and Chemical Language | 18 | [collection.json](collections/chemistry-matter/collection.json) |
| Chemistry · Atomic Structure and Periodicity | 18 | [collection.json](collections/chemistry-atomic/collection.json) |
| Chemistry · Chemical Bonding and Molecular Structure | 18 | [collection.json](collections/chemistry-bonding/collection.json) |
| Chemistry · Moles and Stoichiometry | 18 | [collection.json](collections/chemistry-stoichiometry/collection.json) |
| Chemistry · Gases, Phases, and Solutions | 18 | [collection.json](collections/chemistry-phases/collection.json) |
| Chemistry · Thermochemistry and Spontaneity | 18 | [collection.json](collections/chemistry-thermochemistry/collection.json) |
| Chemistry · Kinetics and Equilibrium | 18 | [collection.json](collections/chemistry-kinetics/collection.json) |
| Chemistry · Acids, Bases, and Solubility | 18 | [collection.json](collections/chemistry-acids/collection.json) |
| Chemistry · Redox and Electrochemistry | 18 | [collection.json](collections/chemistry-electrochemistry/collection.json) |
| Chemistry · Organic Structures and Reactions | 22 | [collection.json](collections/chemistry-organic/collection.json) |
| Biology · Life and Biological Molecules | 18 | [collection.json](collections/biology-life/collection.json) |
| Biology · Cell Structure and Function | 20 | [collection.json](collections/biology-cells/collection.json) |
| Biology · Membrane Transport and Cell Signaling | 19 | [collection.json](collections/biology-membranes/collection.json) |
| Biology · Enzymes and Energy Metabolism | 20 | [collection.json](collections/biology-metabolism/collection.json) |
| Biology · Chromosomes and Inheritance | 18 | [collection.json](collections/biology-inheritance/collection.json) |
| Biology · Gene Expression | 19 | [collection.json](collections/biology-expression/collection.json) |
| Biology · Evolution and Phylogeny | 18 | [collection.json](collections/biology-evolution/collection.json) |
| Biology · Biological Diversity and Classification | 19 | [collection.json](collections/biology-diversity/collection.json) |
| Biology · Plant Structure and Function | 20 | [collection.json](collections/biology-plants/collection.json) |
| Biology · Animal Physiology and Homeostasis | 18 | [collection.json](collections/biology-homeostasis/collection.json) |
| Biology · Nervous and Endocrine Control | 20 | [collection.json](collections/biology-neuroendocrine/collection.json) |
| Biology · Immunity and Infection | 22 | [collection.json](collections/biology-immunity/collection.json) |
| Biology · Ecosystems and Biological Interactions | 20 | [collection.json](collections/biology-ecology/collection.json) |
| Economics · Economic Foundations | 18 | [collection.json](collections/economics-foundations/collection.json) |
| Economics · Markets and Prices | 18 | [collection.json](collections/economics-markets/collection.json) |
| Economics · Consumer Choice | 18 | [collection.json](collections/economics-consumers/collection.json) |
| Economics · Production and Costs | 18 | [collection.json](collections/economics-production/collection.json) |
| Economics · Competition and Market Power | 18 | [collection.json](collections/economics-competition/collection.json) |
| Economics · Strategic Interaction and Information | 18 | [collection.json](collections/economics-games/collection.json) |
| Economics · Externalities and Public Policy | 18 | [collection.json](collections/economics-public/collection.json) |
| Economics · Labor, Income and Inequality | 18 | [collection.json](collections/economics-labor/collection.json) |
| Economics · Measuring the Economy | 18 | [collection.json](collections/economics-indicators/collection.json) |
| Economics · Growth and Development | 18 | [collection.json](collections/economics-growth/collection.json) |
| Economics · Business Cycles and Policy | 18 | [collection.json](collections/economics-cycles/collection.json) |
| Economics · Money, Banking and Interest | 20 | [collection.json](collections/economics-money/collection.json) |
| Economics · International Trade and Exchange Rates | 20 | [collection.json](collections/economics-international/collection.json) |
| Business · Management Foundations | 18 | [collection.json](collections/business-foundations/collection.json) |
| Business · Competitive Strategy and Capabilities | 18 | [collection.json](collections/business-strategy/collection.json) |
| Business Models and Venture Validation | 18 | [collection.json](collections/business-models/collection.json) |
| Business · Organization Design and Coordination | 18 | [collection.json](collections/business-organization/collection.json) |
| Business · Organizational Behavior and Collaboration | 18 | [collection.json](collections/business-behavior/collection.json) |
| Business · Human Resource Management | 18 | [collection.json](collections/business-people/collection.json) |
| Business · Market Insight and Marketing Strategy | 18 | [collection.json](collections/business-marketing/collection.json) |
| Business · Products, Pricing, Channels and Retention | 18 | [collection.json](collections/business-product/collection.json) |
| Business · Accounting and Financial Statements | 18 | [collection.json](collections/business-accounting/collection.json) |
| Business · Costs and Management Control | 18 | [collection.json](collections/business-control/collection.json) |
| Business · Corporate Finance and Project Evaluation | 18 | [collection.json](collections/business-finance/collection.json) |
| Business · Operations and Supply Chains | 18 | [collection.json](collections/business-operations/collection.json) |
| Business · Execution, Change and Governance | 18 | [collection.json](collections/business-execution/collection.json) |
| Psychology · Foundations and Research Methods | 18 | [collection.json](collections/psychology-foundations/collection.json) |
| Psychology · Brain and Nervous System | 18 | [collection.json](collections/psychology-brain/collection.json) |
| Psychology · Sensation and Perception | 18 | [collection.json](collections/psychology-perception/collection.json) |
| Psychology · Attention and Consciousness | 18 | [collection.json](collections/psychology-attention/collection.json) |
| Psychology · Learning and Conditioning | 18 | [collection.json](collections/psychology-learning/collection.json) |
| Psychology · Memory and Learning Strategies | 18 | [collection.json](collections/psychology-memory/collection.json) |
| Psychology · Thinking and Judgment | 18 | [collection.json](collections/psychology-thinking/collection.json) |
| Psychology · Language and Intelligence | 18 | [collection.json](collections/psychology-language/collection.json) |
| Psychology · Motivation and Emotion | 18 | [collection.json](collections/psychology-motivation/collection.json) |
| Psychology · Development Across the Lifespan | 18 | [collection.json](collections/psychology-development/collection.json) |
| Psychology · Personality and Individual Differences | 18 | [collection.json](collections/psychology-personality/collection.json) |
| Psychology · Social Judgment and Relationships | 18 | [collection.json](collections/psychology-social/collection.json) |
| Psychology · Stress and Mental Health Literacy | 18 | [collection.json](collections/psychology-health/collection.json) |
| Philosophy · Introduction and argument | 18 | [collection.json](collections/philosophy-foundations/collection.json) |
| Philosophy · Ancient Greece | 18 | [collection.json](collections/philosophy-greek/collection.json) |
| Philosophy · Hellenistic and Roman Philosophy | 18 | [collection.json](collections/philosophy-hellenistic/collection.json) |
| Philosophy · Medieval Philosophy | 18 | [collection.json](collections/philosophy-medieval/collection.json) |
| Philosophy · Early Modern Rationalism | 18 | [collection.json](collections/philosophy-rationalism/collection.json) |
| Philosophy · Empiricism | 18 | [collection.json](collections/philosophy-empiricism/collection.json) |
| Philosophy · Kant | 18 | [collection.json](collections/philosophy-kant/collection.json) |
| Philosophy · German Idealism | 18 | [collection.json](collections/philosophy-idealism/collection.json) |
| Philosophy · Existence and Phenomenology | 20 | [collection.json](collections/philosophy-existential/collection.json) |
| Philosophy · Analytic philosophy | 18 | [collection.json](collections/philosophy-analytic/collection.json) |
| Philosophy · Chinese Philosophy | 18 | [collection.json](collections/philosophy-chinese/collection.json) |
| Philosophy · Buddhist Philosophy | 18 | [collection.json](collections/philosophy-buddhist/collection.json) |
| Philosophy · Korean and Japanese Philosophy | 21 | [collection.json](collections/philosophy-korean-japanese/collection.json) |
| History · Historical evidence and reasoning | 18 | [collection.json](collections/history-foundations/collection.json) |
| History · Human origins and early food systems | 18 | [collection.json](collections/history-prehistory/collection.json) |
| History · Ancient West Asia and Egypt | 21 | [collection.json](collections/history-west-asia-egypt/collection.json) |
| History · The ancient Mediterranean | 21 | [collection.json](collections/history-mediterranean/collection.json) |
| History · South Asian societies and traditions | 21 | [collection.json](collections/history-south-asia/collection.json) |
| History · East Asia: states, learning, and texts | 18 | [collection.json](collections/history-east-asia/collection.json) |
| History · Islamic worlds: communities and knowledge | 18 | [collection.json](collections/history-islamic-world/collection.json) |
| History · Medieval Europe: institutions and society | 20 | [collection.json](collections/history-medieval-europe/collection.json) |
| History · African histories: states, cities, and knowledge | 18 | [collection.json](collections/history-africa/collection.json) |
| History · Americas and Oceania: diverse Indigenous histories | 18 | [collection.json](collections/history-americas-oceania/collection.json) |
| History · Trade and Cultural Networks | 18 | [collection.json](collections/history-exchange-networks/collection.json) |
| History · Knowledge, Faith, and Early Modern Empires | 20 | [collection.json](collections/history-early-modern/collection.json) |
| History · Revolutions and Industrialization | 18 | [collection.json](collections/history-revolutions-industry/collection.json) |
| History · Imperialism and the World Wars | 18 | [collection.json](collections/history-imperialism-world-wars/collection.json) |
| History · Decolonization and Twentieth-Century Change | 20 | [collection.json](collections/history-decolonization-modern/collection.json) |
| Literature · Foundations of Literary Reading | 18 | [collection.json](collections/literature-foundations/collection.json) |
| Literature · Poetry: Voice and Form | 18 | [collection.json](collections/literature-poetry/collection.json) |
| Literature · Narrative and Perspective | 18 | [collection.json](collections/literature-narrative/collection.json) |
| Literature · Drama: Speech and Action | 18 | [collection.json](collections/literature-drama/collection.json) |
| Literature · Myth and Epic Traditions | 18 | [collection.json](collections/literature-myth-epic/collection.json) |
| Literature · East Asian Classics | 18 | [collection.json](collections/literature-east-asian-classics/collection.json) |
| Literature · Medieval and Early Modern Literature | 18 | [collection.json](collections/literature-medieval-early-modern/collection.json) |
| Literature · Romanticism | 18 | [collection.json](collections/literature-romanticism/collection.json) |
| Literature · Realism and Society | 18 | [collection.json](collections/literature-realism/collection.json) |
| Literature · Modernism and Consciousness | 18 | [collection.json](collections/literature-modernism/collection.json) |
| Literature · Contemporary Literature | 18 | [collection.json](collections/literature-contemporary/collection.json) |
| Literature · World Literature and Translation | 18 | [collection.json](collections/literature-world-literature/collection.json) |
| Literature · Genre Fiction | 18 | [collection.json](collections/literature-genre/collection.json) |
| Literature · Literary Nonfiction | 18 | [collection.json](collections/literature-nonfiction/collection.json) |
| Literature · Literary Criticism | 18 | [collection.json](collections/literature-criticism/collection.json) |
| Quotations · Beginnings and Courage | 8 | [collection.json](collections/quotes-courage/collection.json) |
| Quotations · Persistence and Habit | 8 | [collection.json](collections/quotes-perseverance/collection.json) |
| Quotations · Failure and Recovery | 8 | [collection.json](collections/quotes-resilience/collection.json) |
| Quotations · Change and Uncertainty | 8 | [collection.json](collections/quotes-uncertainty/collection.json) |
| Quotations · Choice and Judgment | 8 | [collection.json](collections/quotes-judgment/collection.json) |
| Quotations · Time and Priorities | 8 | [collection.json](collections/quotes-time/collection.json) |
| Quotations · Learning and Curiosity | 8 | [collection.json](collections/quotes-curiosity/collection.json) |
| Quotations · Creativity and Discovery | 8 | [collection.json](collections/quotes-creativity/collection.json) |
| Quotations · Self-Knowledge and Identity | 8 | [collection.json](collections/quotes-identity/collection.json) |
| Quotations · Emotion and Equanimity | 8 | [collection.json](collections/quotes-equanimity/collection.json) |
| Quotations · Relationships and Listening | 8 | [collection.json](collections/quotes-listening/collection.json) |
| Quotations · Love and Friendship | 8 | [collection.json](collections/quotes-friendship/collection.json) |
| Quotations · Work and Achievement | 8 | [collection.json](collections/quotes-work/collection.json) |
| Quotations · Cooperation and Responsibility | 8 | [collection.json](collections/quotes-responsibility/collection.json) |
| Quotations · Happiness and a Finite Life | 8 | [collection.json](collections/quotes-fulfillment/collection.json) |
| Art · Looking closely | 30 | [collection.json](collections/art-looking/collection.json) |
| Art · Color, light, and composition | 28 | [collection.json](collections/art-visual-elements/collection.json) |
| Art · Materials and pictorial techniques | 25 | [collection.json](collections/art-materials/collection.json) |
| Art · Images of antiquity and the Middle Ages | 25 | [collection.json](collections/art-ancient-medieval/collection.json) |
| Art · Renaissance | 32 | [collection.json](collections/art-renaissance/collection.json) |
| Art · Baroque and Rococo | 26 | [collection.json](collections/art-baroque-rococo/collection.json) |
| Art · Neoclassicism, Romanticism, and Realism | 29 | [collection.json](collections/art-nineteenth-century/collection.json) |
| Art · Impressionism and Post-Impressionism | 26 | [collection.json](collections/art-impressionism/collection.json) |
| Art · New viewpoints in early modern painting | 28 | [collection.json](collections/art-modern/collection.json) |
| Art · Korean painting | 23 | [collection.json](collections/art-korean/collection.json) |
| Art · Chinese painting | 27 | [collection.json](collections/art-chinese/collection.json) |
| Art · Japanese painting and prints | 30 | [collection.json](collections/art-japanese/collection.json) |
| Art · World painting traditions | 29 | [collection.json](collections/art-world/collection.json) |
| Art · People and life in pictures | 27 | [collection.json](collections/art-people-life/collection.json) |
| Art · Reading works side by side | 32 | [collection.json](collections/art-comparisons/collection.json) |
| Music · Intervals | 13 | [collection.json](collections/music-intervals/collection.json) |
| Music · Scales | 8 | [collection.json](collections/music-scales/collection.json) |
| Music · Chords | 8 | [collection.json](collections/music-chords/collection.json) |
| Music · Rhythm | 8 | [collection.json](collections/music-rhythm/collection.json) |
| Astronomy · Cosmic distances | 18 | [collection.json](collections/astronomy-distances/collection.json) |
| Astronomy · Light from the universe | 18 | [collection.json](collections/astronomy-light/collection.json) |
| Astronomy · Gravity and orbits | 18 | [collection.json](collections/astronomy-gravity/collection.json) |
| Astronomy · Our star, the Sun | 18 | [collection.json](collections/astronomy-sun/collection.json) |
| Astronomy · Worlds of the solar system | 20 | [collection.json](collections/astronomy-solar-system/collection.json) |
| Astronomy · Solar System Origins and Small Bodies | 18 | [collection.json](collections/astronomy-formation/collection.json) |
| Astronomy · Properties of Stars | 18 | [collection.json](collections/astronomy-stellar-properties/collection.json) |
| Astronomy · Birth of Stars | 18 | [collection.json](collections/astronomy-star-formation/collection.json) |
| Astronomy · Stellar Evolution | 18 | [collection.json](collections/astronomy-stellar-evolution/collection.json) |
| Astronomy · Stellar Remnants and Black Holes | 18 | [collection.json](collections/astronomy-remnants/collection.json) |
| Astronomy · Milky Way | 18 | [collection.json](collections/astronomy-milky-way/collection.json) |
| Astronomy · Galaxies | 18 | [collection.json](collections/astronomy-galaxies/collection.json) |
| Astronomy · Cosmic History | 18 | [collection.json](collections/astronomy-cosmology/collection.json) |
| Astronomy · Dark Universe | 18 | [collection.json](collections/astronomy-dark-universe/collection.json) |
| Astronomy · Exoplanets | 18 | [collection.json](collections/astronomy-exoplanets/collection.json) |
