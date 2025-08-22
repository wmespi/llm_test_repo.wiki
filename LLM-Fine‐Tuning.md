# Current Parameters
Tuned Model: google/gemma-3-270m

Tuning Dataset (test purposes): databricks/databricks-dolly-15k


# Current Output
Test Prompt: Write a short poem about the ocean.
Training dataset is not reflective of the actual test prompt here. However, even with fine tuning on completely unrelated items, the fine tuned model showed much better performance for the specific task.

## Original Model
Original model does not understand the question and continues to write excessively.

<img width="1001" height="455" alt="Screenshot 2025-08-22 at 5 05 22 PM" src="https://github.com/user-attachments/assets/a74ea20c-d7d6-4991-a33a-ad27d81f65ba" />

## Fine Tuned Model
Actually delivers on the question asked and does not even use the maximum amount of characters available. The poem is not very good but it is a poem.

<img width="587" height="421" alt="Screenshot 2025-08-22 at 5 07 30 PM" src="https://github.com/user-attachments/assets/97b378df-433f-437f-93a1-75e0809d9290" />



# Next Step
- Need to find/create an interesting dataset to explore fine-tuning with
