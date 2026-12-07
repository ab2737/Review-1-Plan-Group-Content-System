# Shared Python Study Guides — Group Content System

**Team:** Angelo Bustamante and Bryan  
**Status:** Checked Release — Version 1.0  
**Release Date:** December 5, 2026

## Project Links

- [Hosted QA Website](https://qa.angelobustamanteselfhost.com/python-guides/)
- [Website Source Code](https://github.com/ab2737/angelo-selfhost-cicd/blob/c27aed5d4b1958b6ad8274dec9b9a9da3009ae13/python-guides/index.html)
- [Successful Deployment](https://github.com/ab2737/angelo-selfhost-cicd/actions/runs/47492483101)
- [Peer Review Issues](https://github.com/ab2737/Review-1-Plan-Group-Content-System/issues)

## Plan

### Problem and Target Audience

Students learning introductory Python often have difficulty finding accurate and organized study materials. Our system provides a shared collection of Python study guides containing explanations, runnable code examples, expected outputs, and citations.

Our target audience is beginner Python students who want reliable and easy-to-understand programming resources.

### Project Scope

The system covers five Python study guides related to lists, tuples, sets, and dictionaries.

The project excludes private course materials, student records, graded assignment answers, and information outside the approved sources.

### Approved Sources

- [Official Python 3.13 Documentation](https://docs.python.org/3.13/tutorial/datastructures.html)
- Original team-written explanations and code examples.

We use version-specific documentation links to maintain consistent and traceable sources.

## Build

### System Architecture

The system uses the following workflow:

1. Select information from approved Python documentation.
2. Transform the information into structured study guides.
3. Store guide records in JavaScript.
4. Retrieve relevant guides using phrase-expanded keyword search.
5. Display explanations, code examples, expected outputs, and source citations.
6. Have teammates verify the accuracy of the content.

### Alternatives Considered

| Approach | Advantages | Limitations | Decision |
|---|---|---|---|
| GraphRAG | Connects related information | Complex for a small collection | Not selected |
| Vector RAG | Supports semantic search | Requires additional infrastructure | Deferred |
| Phrase-expanded keyword search | Simple, efficient, and traceable | Limited to recognized phrases | Selected |

We selected phrase-expanded keyword search because our collection is small and does not require the complexity of a graph or vector database.

### Retrieval Benchmark

| Search Method | Results |
|---|---|
| Exact keyword search | 3/7 passed |
| Phrase-expanded keyword search | 7/7 passed |

Phrase-expanded keyword search performed better because it recognizes beginner-friendly phrases instead of requiring students to know exact Python terminology.

## Improve

### Peer Review 1 — Add More Study Guides

[GitHub Issue #4](https://github.com/ab2737/Review-1-Plan-Group-Content-System/issues/4)

- Feedback: Expand the available Python study guides.
- Change: Angelo added additional study-guide topics.
- Retest: Bryan verified that the additional guides appeared on the hosted website.
- Result: Passed.
- Date: December 5, 2026.

### Peer Review 2 — Improve Search Functionality

[GitHub Issue #5](https://github.com/ab2737/Review-1-Plan-Group-Content-System/issues/5)

- Feedback: Improve the system's ability to recognize different ways of asking questions.
- Change: Angelo improved keyword and phrase matching.
- Retest: Bryan searched for "add one object" and received the correct guide. He also tested an unrelated question and received an insufficient-evidence message.
- Result: Passed.
- Date: December 5, 2026.

## Checked Release

### Release Information

- Version: 1.0
- Release date: December 5, 2026
- Team: Angelo Bustamante and Bryan
- [Hosted QA Release](https://qa.angelobustamanteselfhost.com/python-guides/)
- [Release Source Code](https://github.com/ab2737/angelo-selfhost-cicd/blob/c27aed5d4b1958b6ad8274dec9b9a9da3009ae13/python-guides/index.html)
- [Deployment Evidence](https://github.com/ab2737/angelo-selfhost-cicd/actions/runs/47492483101)

### Setup and Reproduction Steps

The system runs directly in a web browser using HTML, CSS, and JavaScript. No database, API key, or additional installation is required to use the hosted version.

1. Open the hosted QA website.
2. Enter "add one object" in the search bar.
3. Click Find guide.
4. Verify that the Append one item guide appears.
5. Open the cited Python documentation.
6. Expand Compare retrieval checks.
7. Click Run import checks.
8. Enter "123456" in the search bar.
9. Verify that the system returns an insufficient-evidence message.

### Source-to-Output Trace

**Guide ID:** G-001

**User Input:** "add one object"

**Source:** [Python 3.13 — More on Lists](https://docs.python.org/3.13/tutorial/datastructures.html#more-on-lists)

The system matches the beginner-friendly phrase "add one object" to the Append one item study guide.

The guide explains that the append method adds an item to the end of a Python list.

**Code example:**

    topics = ["lists"]
    topics.append("dictionaries")
    print(topics)

**Expected and verified output:**

    ['lists', 'dictionaries']

The reader can verify the explanation by running the Python example and visiting the original documentation.

![Source Trace](source-trace.png)

### System Storage

The system stores structured study-guide records containing:

- Unique guide ID
- Guide title
- Search keywords and phrases
- Source URL and section
- Explanation
- Python code example
- Expected output

The approved guides are stored in JavaScript records. Import testing uses temporary browser memory rather than a persistent database.

### Permissions and Review Workflow

| Action | Permission |
|---|---|
| Search study guides | Public visitors |
| View source citations | Public visitors |
| Run temporary import checks | Public visitors |
| Modify permanent guide records | Authorized repository contributors |
| Review study-guide content | Assigned teammate |
| Deploy website changes | Authorized repository maintainer |

Public visitors cannot permanently modify the shared collection.

Angelo and Bryan review explanations, citations, and code examples through GitHub. Human verification is required before content should be considered reliable.

### Integration and Validation Testing

The hosted release was tested on December 5, 2026. Additional verification of the hosted results was performed on December 6, 2026 with AI assistance.

| Test | Expected Result | Actual Result | Status |
|---|---|---|---|
| First import | Add 5 guides | 5 added | PASS |
| Repeated import | Add no duplicate guides | 0 added | PASS |
| Duplicate prevention | Skip duplicate records | 5 skipped | PASS |
| Invalid import | Reject invalid record | 1 rejected | PASS |
| Final collection | Contain 5 unique guides | 5 guides | PASS |
| Retrieval checks | Pass all 9 checks | 9/9 passed | PASS |
| Invalid search | Return insufficient evidence | Insufficient evidence | PASS |

![Import and Retrieval Checks](import-checks.png)

![Invalid Input Test](invalid-input.png)

### Results

The integration tests demonstrate that the system can retrieve relevant study guides, prevent duplicate imports, reject invalid records, and provide traceable source citations.

The system passed nine hosted retrieval and validation checks. These checks are separate from the original seven-query comparison between exact keyword search and phrase-expanded keyword search.

### Known Limitations and Unfinished Work

- The collection currently contains only five study guides.
- Imports use bundled records instead of automatically retrieving external documentation.
- Imported records are stored temporarily in browser memory.
- Automated source content hashing has not been implemented.
- Review permissions are managed through GitHub instead of an in-app login system.
- Live LLM-generated responses are outside the current scope.
- Search results are limited to recognized keywords and phrases.

### Individual Contributions

#### Angelo Bustamante

- Coordinated repository structure and architecture decisions.
- Deployed the hosted website.
- Implemented phrase-expanded keyword search.
- Expanded the study-guide collection.
- Added import validation and duplicate prevention with AI assistance.
- Prepared retrieval and invalid-input checks.
- Retested improvements based on Bryan's feedback.

#### Bryan

- Reviewed study-guide content and search requirements.
- Provided peer-review feedback to Angelo.
- Tested supported and unsupported search queries.
- Verified the G-001 Python example and documentation citation.
- Tested repeated imports, duplicate prevention, and invalid records.

### Teammate Checks

Angelo reviewed Bryan's feedback and retested the hosted website after implementing the requested improvements.

Bryan independently checked Angelo's search improvements, additional study guides, source citations, import validation, and duplicate prevention.

The results and peer-review changes are documented in the linked GitHub issues.

## Review 4 - Improve

### Live Demo and Repository

- [Live Python Guides](https://angelobustamanteselfhost.com/python-guides/)
- [Application Repository](https://github.com/ab2737/angelo-selfhost-cicd)
- [Official Python 3.13 Documentation](https://docs.python.org/3.13/)

### Peer Evaluation
[Review 4 - Peer Feedback Issue #8](https://github.com/ab2737/Review-1-Plan-Group-Content-System/issues/8)

**Reviewer:** Kushal Patel, IS-373

**Task:** Independently search for "tuple," examine the returned
Python example, and verify the information using its linked
official documentation.

### Peer Evaluation Results

The reviewer found the guide clear and easy to use. Searching
"tuple" returned a relevant example with the expected output.
The linked Python 3.13 documentation supported the information
presented. He just suggested to make it look better and maybe 
have listed what we can search.

The reviewer also confirmed that the retrieval comparison
passed all checks and that duplicate imports were correctly
skipped.

| Check | Result |
|---|---|
| Search relevance | Passed |
| Expected Python output | Passed |
| Source verification | Passed |
| Retrieval comparison | Passed |
| Duplicate import handling | Passed |

## Peer Feedback, Improvements and Retest

**Reviewer:** Kushal Patel (IS-373)

### Initial Feedback
The reviewer found the Python Guides clear and easy to use.
However, he recommended improving the visual design and
providing suggested search terms.

### Improvements Implemented
- Redesigned the website with a modern blue color scheme.
- Improved typography, spacing, and result cards.
- Added suggested search terms beneath the existing search bar.
- Preserved the retrieval functionality and source citations.

### Retest Results
After reviewing the updated website, Kushal stated that
the website looked great and seemed really good.

All nine retrieval checks and five suggested searches
also passed internal testing.

### Design Decision
We chose simple helper text instead of additional buttons
or dropdown menus to keep the search interface uncluttered.

### Individual Contributions

- Angelo Bustamante: Redesigned the website's visual
  appearance based on peer feedback, improving its colors,
  layout, typography, and spacing.

- Bryan Fontanez: Improved search usability by providing
  suggested search terms and checked retrieval accuracy,
  source citations, and import validation.
  
### System Limitations

The system currently supports five approved Python guides.
It uses keyword and phrase-based retrieval rather than AI-generated
answers. Unsupported searches return an insufficient evidence
message. The system does not use a persistent database.

### Help Received

ChatGPT assisted with website styling and improving the
search interface. Our team reviewed the changes and checked
that the existing functionality was preserved.


### Conclusion

The checked release demonstrates a functional group content system that retrieves source-cited Python study guides, validates imports, prevents duplicate records, and handles unsupported input.

Although the system has limited coverage, it meets our current project scope and provides a foundation for future improvements.
