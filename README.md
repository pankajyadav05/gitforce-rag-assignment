# **Assignment: Customer Support Intelligence System**

## **Overview**

Build a customer-support agent that can:

- Answer product-documentation questions using **Pinecone vector search**
- Check order status through a **mock Order Status API**
- Detect and route refund requests to a **Refund Specialist Agent**
- Maintain **short-term conversation context** for follow-up queries

---

## **Requirements**

### **1. Vector Search Tool (Pinecone)**

- Implement a tool/interface that queries Pinecone and returns top-k relevant document chunks.

---

### **2. Order Status Mock API**

- Implement an in-process simulated API that returns structured order information for a given order ID.
- Handle invalid or unknown order IDs gracefully.

---

### **3. Refund Routing**

- Implement routing logic that:

  - Uses Pinecone vector search for documentation queries
  - Calls the mock API for order-status queries
  - Detects refund intent and routes the query to a **Refund Specialist Agent**

- The routing rule must be explainable (e.g., keyword/intent-based).

---

### **4. Conversation Context**

- Maintain session-scoped short-term memory of recent turns.
- Use memory to resolve follow-up queries (e.g., implicit references).
- Memory should be viewable and resettable.

---

## **Example Questions the Agent Should Handle**

### **Documentation / Product Knowledge**

- “How do I reset the device?”
- “Does this product support Bluetooth 5.0?”
- “What’s the warranty duration?”
- “How do I update the firmware?”

### **Order Status**

- “What is the status of order ORD12345?”
- “When will my USB-C hub arrive?”
- “Has my laptop stand been delivered?”

### **Refund / Issue Escalation**

- “I want a refund for my last order.”
- “The item I received is damaged, what do I do?”
- “Please help me return this product.”
- “I need to cancel and get my money back.”

### **Contextual Follow-ups**

- “When will it arrive?” (after asking about an order)
- “What about its warranty?” (after discussing a product)

---

## **Notes**

- Keep components modular: vector tool, routing, API simulator, specialist agent, memory.
