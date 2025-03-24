# Custom Bubblesheet Design

## Overview
The GradeFalcon OMR (Optical Mark Recognition) system supports highly customizable bubble sheets for different types of assessments. This page explains the design principles and implementation details of custom bubble sheets.

## Layout Principles
Custom bubble sheets in GradeFalcon follow a specific layout structure:

- Each page is divided into a **4-column by 25-row grid** layout
- Questions of the same type are arranged vertically with sequential question numbers
- A column is filled vertically before moving to the next column
- Different question types are organized into separate blocks
- An empty row is inserted between different blocks for better visual separation

## Question Blocks
Each block groups questions of the same type. The system supports several types of questions including:

- Multiple-choice questions (MCQ) with various numbers of options (4, 5, etc.)
- True/False questions (TF)
- Grid-based responses

## Layout Algorithm
The layout algorithm follows these principles:

1. Group questions by type into blocks
2. For each block:
   - Assign questions to columns, filling vertically
   - Move to the next column when current column is full
   - If a block doesn't fit on one page, continue on the next page
3. Always leave an empty row between different blocks
4. Maintain sequential question numbering across all pages

## Adding New Question Types
To add a new question type, modifications are needed in several files:

1. In `templateConstants.js`:
   - Add a mapping in `fieldTypeMapping` where the key is the name used in the web application and the value is the name used in the OMR checker
   - Add bubble configuration in `presetCustomBubbleFieldTypes` with appropriate `bubbleValues` and `direction`
   - Add LaTeX commands in `LATEX_COMMANDS` for generating the bubbles in the PDF

2. In `templateGenerator.js`:
   - Modify `usedCommandTypes` to dynamically add the new question type

## Technical Implementation
The system generates both:
- LaTeX templates for PDF rendering
- JSON templates for the OMR scanner

These templates ensure consistent positioning of questions and accurate mark detection.

## Example
For example, a custom bubble sheet with 40 multiple-choice questions (5 options) and 10 True/False questions would be laid out as follows:

- First block: MCQ questions 1-40 distributed across columns
- Empty row 
- Second block: TF questions 41-50 distributed across columns
- All question numbers appear in sequential order for easy reference 