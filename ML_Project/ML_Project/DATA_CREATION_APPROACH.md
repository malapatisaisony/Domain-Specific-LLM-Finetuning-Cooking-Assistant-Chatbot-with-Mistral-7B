# Data Creation Approach

## Overview

This project uses **manually-created question-answer pairs** as the training data approach, one of the three options outlined in the project specification.

## Approach Chosen: Manual Q&A Pairs (100+)

We created **100 high-quality question-answer pairs** manually, covering the cooking and recipe domain.

---

## Why Manual Creation?

### ✅ Pros

1. **Quality Control**: Every Q&A pair is carefully crafted to be accurate, detailed, and helpful
2. **Domain Expertise**: Leverages actual cooking knowledge and common questions people ask
3. **Consistency**: Uniform style, format, and level of detail across all pairs
4. **Practical Focus**: Addresses real problems home cooks encounter
5. **No Hallucination**: All information is verified and accurate
6. **Instruction Format**: Naturally fits the chatbot use case
7. **Balanced Coverage**: Intentionally covers diverse topics within the domain

### ❌ Cons

1. **Time-Consuming**: Takes significantly longer than synthetic generation
2. **Limited Scale**: 100 pairs vs potentially thousands with synthetic methods
3. **Single Perspective**: Reflects one person's knowledge and style
4. **Coverage Gaps**: May miss some topics without systematic generation
5. **Less Diverse Phrasing**: Questions may follow similar patterns

---

## Alternative Approaches Considered

### 1. Text Completion Approach

**How it works**: Use raw cooking text (recipes, blog posts, cookbooks) and train the model to predict next tokens.

**Why we didn't choose it**:
- Less suitable for chatbot applications (our goal)
- Requires more data preprocessing
- Harder to control what knowledge the model learns
- Better for general language modeling, not Q&A

### 2. Synthetic Q&A Generation (Using LLM)

**How it works**: Use Google Gemini Flash 2.5 or similar LLM to generate Q&A pairs from source text.

**Why we didn't choose it**:
- Quality concerns: LLMs can generate plausible but incorrect cooking advice
- Less control over accuracy (cooking has safety implications)
- Would require source material collection and processing
- Additional complexity in prompt engineering
- Risk of inconsistent quality across generated pairs

**Note**: Synthetic generation would be excellent for:
- Domains where factual accuracy is less critical
- When you have high-quality source documents
- Scaling to thousands of examples quickly
- Literary or creative domains

---

## Our Dataset Details

### Structure

Each Q&A pair follows this format:
```json
{
  "question": "How do I make perfect risotto?",
  "answer": "To make perfect risotto: 1) Use arborio or carnaroli rice..."
}
```

### Coverage Areas (100 Q&A pairs)

1. **Basic Techniques** (20 pairs)
   - Cooking methods: sautéing, roasting, frying, boiling
   - Food prep: chopping, dicing, julienning
   - Temperature control and doneness testing

2. **Recipe Fundamentals** (15 pairs)
   - Ingredient ratios (rice, pasta, dough)
   - Cooking times and temperatures
   - Essential recipes (stocks, sauces, dough)

3. **Ingredient Substitutions** (10 pairs)
   - Butter vs oil in baking
   - Egg replacements
   - Dairy alternatives
   - Emergency substitutions

4. **Troubleshooting** (20 pairs)
   - Why did my cake sink?
   - Why is my bread dense?
   - How to fix broken sauces
   - Preventing common failures

5. **Baking Science** (15 pairs)
   - Leavening agents (baking soda vs powder)
   - Gluten development
   - Temperature effects
   - Resting dough importance

6. **Advanced Techniques** (10 pairs)
   - Emulsions (mayo, hollandaise)
   - Caramelization
   - Tempura batter
   - Deglazing

7. **Food Safety & Storage** (10 pairs)
   - Proper defrosting
   - Food storage
   - Reheating safely
   - Marinating times

### Quality Standards

Each Q&A pair was created to meet these criteria:

1. **Accurate Information**: All cooking facts verified
2. **Actionable**: Specific steps, times, and temperatures
3. **Complete**: Sufficient detail to actually use the advice
4. **Conversational**: Natural question phrasing
5. **Helpful**: Addresses real problems people have
6. **Safe**: Includes food safety considerations where relevant
7. **Practical**: Uses common ingredients and equipment

---

## Data Split

- **Training Set**: 85% (85 Q&A pairs)
  - Used to finetune the model
  - Covers all major topic areas
  - Balanced distribution across categories

- **Validation Set**: 15% (15 Q&A pairs)
  - Held out for evaluation
  - Represents similar distribution to training
  - Used to calculate perplexity and assess improvement

---

## Comparison to Other Approaches

| Aspect | Manual (Our Choice) | Text Completion | Synthetic LLM |
|--------|---------------------|-----------------|---------------|
| **Quality** | Very High | Medium | Variable |
| **Accuracy** | Verified | Depends on source | Requires validation |
| **Scale** | Limited (100) | Large possible | Very large possible |
| **Time to Create** | High | Medium | Low |
| **Control** | Complete | Low | Medium |
| **Chatbot Fit** | Excellent | Poor | Excellent |
| **Consistency** | High | Low | Medium |
| **Domain Safety** | Safe | Depends | Risk of errors |

---

## Validation Data Strategy

Following project guidelines for Q&A data, we:

1. **Used open-ended questions** for training (allows natural responses)
2. **Could add multiple-choice** for validation (easier accuracy measurement)
3. **Avoided overlap**: Validation questions test generalization, not memorization
4. **Maintained distribution**: Validation set covers same topic areas as training

Example validation approach:
- Training: "How do I make perfect risotto?"
- Validation: "What's the best technique for creamy risotto?" (similar but different)

---

## Results of This Approach

### Expected Outcomes

With 100 manually-crafted pairs, we expect:

1. **Measurable Improvement**: 15-30% perplexity reduction
2. **Domain Specificity**: Responses use cooking terminology and structure
3. **Accuracy**: Information should be factually correct
4. **Style Transfer**: Adopts the instructional tone from training data
5. **Generalization**: Can handle variations of trained questions

### Limitations

1. **Coverage**: Can't answer questions far outside training distribution
2. **Scale**: Less comprehensive than models trained on thousands of examples
3. **Edge Cases**: May struggle with very unusual cooking questions
4. **Creativity**: Limited to patterns seen in training data

---

## Why This Approach Works for This Project

1. **Fits Chatbot Goal**: Q&A format directly matches chatbot use case
2. **Quality Over Quantity**: 100 high-quality pairs more valuable than 1000 mediocre ones
3. **Computational Efficiency**: Smaller dataset means faster training
4. **Evaluation Clarity**: Easy to assess if model learned cooking knowledge
5. **Safety**: Cooking advice needs to be accurate (manual verification ensures this)
6. **Meets Requirements**: Project specifies "at least 100 Q&A pairs" ✓

---

## Future Enhancements

If expanding this project, we could:

1. **Hybrid Approach**: Combine manual (100) + synthetic (500) for breadth
2. **Crowdsourcing**: Collect real questions from cooking forums
3. **Multi-turn Conversations**: Create dialog datasets for follow-up questions
4. **Recipe Integration**: Add complete recipes as training examples
5. **Image-Text Pairs**: Include cooking technique images (if model supports)

---

## Conclusion

The **manual Q&A creation approach** was chosen because:
- It best serves the chatbot application
- Ensures high quality and accuracy
- Provides complete control over content
- Meets project requirements
- Fits within available time and resources

While synthetic generation could scale faster, manual creation ensures every piece of training data is accurate, helpful, and appropriate for teaching someone to cook. Given cooking's practical and safety implications, this quality-first approach is the right choice.

---

## Data Creation Process

### Step 1: Topic Identification
- Brainstormed common cooking questions
- Identified knowledge gaps home cooks face
- Categorized into themes

### Step 2: Question Writing
- Phrased naturally (as people actually ask)
- Varied question structures
- Covered basic to advanced levels

### Step 3: Answer Creation
- Researched accurate information
- Structured answers clearly (numbered steps when appropriate)
- Included specific details (temps, times, measurements)
- Added pro tips and common mistakes

### Step 4: Review & Refinement
- Verified accuracy of all facts
- Ensured consistent style
- Checked for completeness
- Validated against cooking resources

### Step 5: Formatting
- Converted to JSON structure
- Ensured proper escaping
- Validated JSON syntax
- Organized by category

---

## Supporting Documentation

- **Data File**: `data/cooking_qa.json`
- **Training Code**: `finetune_mistral.ipynb`
- **Validation**: Perplexity measurement on held-out set
- **Testing**: Interactive human evaluation in notebook

---

**Total Time Investment**: ~8-10 hours
- Research and planning: 1 hour
- Q&A creation: 5-6 hours  
- Review and refinement: 1-2 hours
- Formatting and validation: 1 hour

**Result**: High-quality, domain-specific dataset ready for finetuning a cooking assistant chatbot.
