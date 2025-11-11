# 🧩 User Stories Essays

## 📡 External Resources  
When integrating with external systems, treat them as **customers**, following a concept popularized by Mike Cohn.  

> Example:  
> “As an ERP, I need to receive order values so I can process invoices automatically.”

This mindset helps you write stories for non-human “users” (systems, APIs) by focusing on **value**, not just roles.

---

## ⚙️ Job Stories  
Job stories were developed by Intercom and popularized by Alan Klement. They emphasise **context**, **motivation**, and **outcome** rather than simply who is doing something.

**Template:**  
> When [situation], I want to [motivation], so I can [expected outcome].

### ✅ Why it matters
- It anchors the story in a real _situation_ (“when…”) rather than a vague role.
- It helps surface the **causality** and **motivation** behind user behavior, not just the action.
- It reduces reliance on personas and avoids assumptions about “who” rather than “why.”

### Examples of situations:  
- When a product is registered…  
- When a file is attached…  
- When an email is sent…  
- When viewing recent orders…  
- When searching for a product by name…

#### Example comparison  
**Job Story:**  
> When searching by US ZIP code, I want to be required to enter a 5- or 9-digit code so I don’t waste time searching for a clearly invalid postal code.

**User Story:**  
> As a user, I want to be required to enter a 5- or 9-digit postal code so I don’t waste time searching for a clearly invalid postal code.

Here, the job story adds important **context** (“when searching by US ZIP code”) and emphasises **why** the behavior matters, rather than focusing only on the user role. 

---

## 🧭 When to Use Each Approach  

- **User Stories**: Use when your product serves **distinct user types or roles**, and understanding who the user is gives insight into their goals and behaviors.  
- **Job Stories**: Use when **context, triggers, or motivations** matter more than “who” is doing the action — especially when user roles are similar or uniform.  
  > A good heuristic: if you find yourself writing many stories starting with “As a user…”, you might benefit from switching some of them to job stories to better capture context. 

---

## 🔄 Combining the Strengths  
You don’t need to pick one method exclusively. You can **blend** them to maximise clarity and value.

- **Add a role to a job story:**  
  > When searching by postal code, a buyer wants to be required to enter a valid code so the buyer doesn’t waste time searching for an invalid one.

- **Add context to a user story:**  
  > As a user who is searching by postal code, I want to be required to enter a valid code so I don’t waste time searching for an invalid one.

Both adapt together the benefits of **motivation/context** (job stories) and **empathy/role** (user stories). 

---

## 📌 Summary  
- Job stories shift focus from _who_ to _when_ and _why_.  
- They encourage teams to explore **situations, motivations and outcomes** rather than assuming roles.  
- User stories remain valuable when roles differ meaningfully, but may lack context about triggers or motivations.  
- Use the method or hybrid format that best clarifies **value** and **intent** in your backlog.  

---

## 🧱 TODO

- [ ] User Story Mapping
- [ ] User Stories Applied
