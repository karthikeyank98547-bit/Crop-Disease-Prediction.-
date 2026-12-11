# Crop Disease Prediction — Current Prototype

This repository currently contains a small JavaScript demonstration function in `Script.js`.

## Current behavior

The `predictDisease()` function:

1. Finds the page element with the ID `result`.
2. Displays an “Analyzing leaf image...” status message.
3. Waits for two seconds.
4. Displays the fixed text “Possible Disease: Leaf Spot”.

## Important implementation note

The current script is a UI demonstration only. It does **not** read or preprocess an uploaded leaf image, run a trained machine-learning model, or calculate a disease prediction. The displayed disease label is hard-coded and must not be presented as a real diagnostic result.

## Run / integrate

Include `Script.js` in a page that contains an element with `id="result"`, then call `predictDisease()` from a user action.

Example:

```html
<div id="result" aria-live="polite"></div>
<button type="button" onclick="predictDisease()">Check demo</button>
<script src="Script.js"></script>
```

## Suggested next development steps

- Add an image upload control and validate file type and size.
- Preview the selected leaf image.
- Connect a trained crop-disease classification model through a clearly defined inference endpoint.
- Apply the same image resizing and normalization used during model training.
- Display the predicted class and confidence only when returned by the model.
- Test the model with unseen images and document its evaluation metrics.

## Repository

[Crop Disease Prediction source](https://github.com/karthikeyank98547-bit/Crop-Disease-Prediction.-)

Built by **Karthikeyan K**.
