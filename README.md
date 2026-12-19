# SmartLogix AI

SmartLogix AI helps independent garages decide which spare parts to buy within a fixed budget. Owners can ask questions in Hindi, Hinglish or English and see which shortages remain unresolved.

[Open the Cloud Run demo](https://smartlogix-ai-579050079697.asia-east1.run.app/) · [AI Studio website](https://smartlogix-ai.ai.studio/)

## Try the demo

1. Sign in and select the **Demo Data** workspace. Load the sample inventory if it is empty.
2. Open **AI Assistant** and ask “₹10,000 mein agle 30 din ke liye kya kharidun? Balanced plan dikhao.”
3. In **AI Purchase Planner**, expand the exclusions to see why each part was skipped.
4. In **What-If Simulator**, select **Supplier Delay +7 Days** to see how the plan changes.
5. In **Invoice Scanner**, try the synthetic discrepancy bill. Review the warnings without approving changes.

## Example result

In one run with 50 synthetic spare parts and 90 days of simulated sales, the balanced plan allocated ₹9,945 across three products, leaving ₹55. It projected ₹3,510 in gross margin and funded two of eight critical parts. Actual results depend on demand, prices and stock.

## How it works

Gemini calls inventory and planning tools. The optimizer calculates purchase quantities subject to the budget, supplier pack sizes and stock levels. The owner reviews recommendations before approving a purchase.

Built with React, TypeScript, Node.js, Gemini, Firebase Authentication, Firestore and Google Cloud Run.
