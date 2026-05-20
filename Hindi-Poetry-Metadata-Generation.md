# A Computational Linguistic Approach for Metadata Generation for Hindi Poetry

## Introduction
This research paper explores the use of Computational Linguistics and Natural Language Processing (NLP) techniques for automatic metadata generation in Hindi poetry. The research focuses mainly on identifying Hindi poetic structures known as “Chhand” using rule-based computational methods.

Hindi poetry has a rich literary heritage, but the traditional knowledge related to poetic composition rules is gradually disappearing. This research attempts to preserve and digitally process that knowledge through computational approaches.


## Main Objective
The primary goal of the research is to develop an automatic metadata generator capable of:

- Identifying Hindi poetic meters (Chhand)
- Generating structured metadata for poems
- Classifying poetic structures automatically
- Supporting future digital libraries and search systems for Hindi poetry


## Key Concepts

### 1. Computational Linguistics
Computational Linguistics is the study of how computers can process and understand human languages using computational methods.

### 2. Natural Language Processing (NLP)
NLP is a branch of Artificial Intelligence that enables computers to analyze and understand human language data.

### 3. Metadata Generation
Metadata refers to “data about data.”  
In this research, metadata includes:
- Chhand type
- Character count
- Word count
- Matra count
- Line count
- Poetic structure details

### 4. Chhand
“Chhand” refers to poetic meter or verse structure in Hindi poetry. Different Chhands follow different rules based on:
- Matra count
- Character sequence
- Rhythm patterns
- Pause structures


## Types of Chhand Discussed

### Matrik Chhand
Based on fixed Matra counts.

### Varnik Chhand
Based on fixed character counts and sequences.

### Muktak Chhand
Free-form poetic structure without strict rules.


## Methodology Used

The system follows a rule-based computational pipeline:

1. Input Hindi poem in UTF-8 format
2. Text preprocessing
3. Line separation
4. Stanza (Charan) separation
5. Word separation
6. Character-level analysis
7. Matra allocation
8. Chhand detection
9. Metadata generation

The system uses predefined poetic rules to identify poetic structures automatically.


## Additional Features

### Stopword Filtering
Hindi stopwords are removed to improve processing efficiency.

### WordNet Integration
The system integrates Hindi WordNet to:
- provide word meanings,
- show example usages,
- improve poem understanding.

### Example Suggestion System
Detected Chhands are linked with example poems using JSON-based mappings.

### Alankar Detection
The research also explores the detection of Hindi figures of speech (Alankar).


## Dataset and Results

- Total records tested: 3330
- Chhand types analyzed: 53+
- Additional Chhand types modeled: 50
- Final accuracy achieved: 94.98%

Some Chhands achieved nearly 100% detection accuracy.


## Major Contributions

- Structured hierarchy of Hindi Chhands
- Rule-based Hindi poetry metadata generator
- Automatic Chhand detection system
- Hindi poetry corpus development
- Integration of NLP and Computational Linguistics with Hindi literature


## What I Learned From This Paper

- How NLP can be applied to literature
- Importance of metadata in search systems
- Basics of Hindi poetic meter analysis
- Role of Computational Linguistics in language preservation
- How rule-based systems work in NLP


## Future Scope

Possible future advancements include:
- Deep Learning based Chhand classification
- AI-powered Hindi poetry recommendation systems
- Hindi poetic search engines
- Context-aware Alankar detection
- Advanced semantic analysis of Hindi literature


## My Thoughts
This paper is a very interesting example of combining traditional Hindi literature with modern computational techniques. The research opens a new direction in Hindi NLP and demonstrates how technology can help preserve literary knowledge digitally.
