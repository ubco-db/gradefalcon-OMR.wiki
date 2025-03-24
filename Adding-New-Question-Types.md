# Adding New Question Types

This guide provides detailed instructions on how to add new question types to the GradeFalcon OMR system.

## Overview

Adding a new question type involves modifying several components:
1. Adding mapping configurations in `templateConstants.js`
2. Updating the template generator in `templateGenerator.js`

## Step-by-Step Guide

### 1. Update `templateConstants.js`

Three key areas need to be modified in the `templateConstants.js` file:

#### a. Add to `fieldTypeMapping`

Add an entry to the `fieldTypeMapping` object:

```javascript
fieldTypeMapping: {
  // Existing mappings
  MCQ4: "QTYPE_MCQ4",
  MCQ5: "QTYPE_MCQ5",
  TF: "CUSTOM_TF",
  
  // Add your new mapping here
  // Key: name used in web application
  // Value: name used in OMR checker
  MCQ6: "QTYPE_MCQ6",  // Example: 6-option multiple choice
},
```

#### b. Add to `presetCustomBubbleFieldTypes`

Define the bubble configuration for the OMR scanner:

```javascript
presetCustomBubbleFieldTypes: {
  // Existing types
  CUSTOM_TF: {
    bubbleValues: ["T", "F"],
    direction: "horizontal",
  },
  
  // Add your new type here
  CUSTOM_MCQ6: {
    bubbleValues: ["A", "B", "C", "D", "E", "F"],
    direction: "horizontal",
  }
},
```

The `bubbleValues` array defines the labels for each bubble, and `direction` determines whether bubbles are arranged horizontally or vertically.

#### c. Add to `LATEX_COMMANDS`

Create a new LaTeX command for generating the bubbles in the PDF:

```javascript
// For a new multiple choice type with 6 options
mcq6OptionsCommand: `
  % MCQ type with 6 options
  \\newcommand{\\mcq6Options}[1]{%
    % Param 1: question number
    \\begin{minipage}{1.7in}%
      \\makebox[0.5in][r]{\\textbf{#1}}\\hspace{0.1in}
      \\begin{tikzpicture}[baseline=-0.5ex, scale=1]%
        \\foreach \\i in {1,...,6} {%
          \\ifcase\\i\\or\\def\\optletter{A}\\or\\def\\optletter{B}\\or\\def\\optletter{C}\\or\\def\\optletter{D}\\or\\def\\optletter{E}\\or\\def\\optletter{F}\\fi%
          \\node at (\\i*0.5,0) {\\scriptsize \\optletter};%
          \\draw (\\i*0.5,0) circle (0.18);%
        }%
      \\end{tikzpicture}%
    \\end{minipage}%
  }
`,
```

### 2. Update `templateGenerator.js`

In the `generateLatexDocument` function, ensure your new command is included conditionally:

```javascript
// Generate complete LaTeX document
return `
  ${LATEX_COMMANDS.documentHeaderTemplate}
  
  ${LATEX_COMMANDS.circleCommand}
  ${usedCommandTypes.has('mcqOptions') ? LATEX_COMMANDS.mcqOptionsCommand : ''}
  ${usedCommandTypes.has('tfOptions') ? LATEX_COMMANDS.tfOptionsCommand : ''}
  ${usedCommandTypes.has('gridOptions') ? LATEX_COMMANDS.gridOptionsCommand : ''}
  ${usedCommandTypes.has('wideOptions') ? LATEX_COMMANDS.wideOptionsCommand : ''}
  ${usedCommandTypes.has('mcq6Options') ? LATEX_COMMANDS.mcq6OptionsCommand : ''}  // Add this line
  ${usedCommandTypes.has('placeQuestionAt') ? LATEX_COMMANDS.placeQuestionAtCommand : ''}
  ${LATEX_COMMANDS.cornerMarkersCode}
  ${studentIdCode}
  ${gridLayoutCode}
  
  \\begin{document}
  // ... rest of document
`;
```

Also, modify the `calculateQuestionDistribution` function to handle the new question type:

```javascript
// In the getQuestionTypeInfo function or its equivalent
if (questionType.startsWith('MCQ')) {
  const optCount = parseInt(questionType.substring(3)) || 5;
  
  if (optCount > 6) {
    // Wide type for many options
    // ... existing code
  } else if (optCount === 6) {
    // New MCQ6 type
    typeInfo.typeCommand = `\\mcq6Options{QNUM_PLACEHOLDER}`;
    typeInfo.optionType = `mcq6Options`;
    typeInfo.cmdType = 'mcq6Options';
  } else {
    // Standard multiple choice
    // ... existing code
  }
}
```

## Testing Your New Question Type

After adding the new question type:

1. Generate a test bubble sheet that includes the new question type
2. Verify that the PDF correctly displays the bubbles
3. Test the OMR scanner to ensure it correctly recognizes marks on the new question type

## Example: Adding a Numeric Response Type

Here's a complete example for adding a numeric response question type:

### Step 1: Update `templateConstants.js`

```javascript
// Add to fieldTypeMapping
fieldTypeMapping: {
  // Existing mappings
  MCQ5: "QTYPE_MCQ5",
  TF: "CUSTOM_TF",
  
  // New numeric response type
  NUM: "CUSTOM_NUM",
},

// Add to presetCustomBubbleFieldTypes
presetCustomBubbleFieldTypes: {
  // Existing types
  CUSTOM_TF: {
    bubbleValues: ["T", "F"],
    direction: "horizontal",
  },
  
  // New numeric type
  CUSTOM_NUM: {
    bubbleValues: ["0", "1", "2", "3", "4", "5", "6", "7", "8", "9"],
    direction: "horizontal",
  }
},

// Add to LATEX_COMMANDS
numericResponseCommand: `
  % Numeric response type
  \\newcommand{\\numericResponse}[1]{%
    % Param 1: question number
    \\begin{minipage}{3.5in}%
      \\makebox[0.5in][r]{\\textbf{#1}}\\hspace{0.1in}
      \\begin{tikzpicture}[baseline=-0.5ex, scale=1]%
        \\foreach \\i in {0,...,9} {%
          \\node at (\\i*0.5 + 0.5,0) {\\scriptsize \\i};%
          \\draw (\\i*0.5 + 0.5,0) circle (0.18);%
        }%
      \\end{tikzpicture}%
    \\end{minipage}%
  }
`,
```

### Step 2: Update `templateGenerator.js`

```javascript
// Add conditional inclusion in generateLatexDocument
${usedCommandTypes.has('numericResponse') ? LATEX_COMMANDS.numericResponseCommand : ''}

// Handle the new type in calculateQuestionDistribution
else if (questionType === 'NUM') {
  typeInfo.typeCommand = `\\numericResponse{QNUM_PLACEHOLDER}`;
  typeInfo.optionType = 'numericResponse';
  typeInfo.cmdType = 'numericResponse';
}
```

With these changes, the system will now support numeric response questions on custom bubble sheets. 