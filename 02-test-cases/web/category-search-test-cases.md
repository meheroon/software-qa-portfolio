# Category Search Test Cases

## TC-CAT-001

### Title

Search using an exact existing category name.

### Expected Result

Matching existing category should be displayed.

---

## TC-CAT-002

### Title

Search using a partial category name.

### Expected Result

Relevant matching categories should be displayed.

---

## TC-CAT-003

### Title

Search using a category that does not exist.

### Expected Result

No matching category message should be displayed.

---

## TC-CAT-004

### Title

Search with leading and trailing spaces.

### Expected Result

Input should be trimmed and valid matching results should still be returned.

---

## TC-CAT-005

### Title

Search using different letter casing.

### Expected Result

Search should behave consistently where category search is case-insensitive.

---

## TC-CAT-006

### Title

Attempt to create a duplicate category.

### Expected Result

Application should identify the existing category and prevent unintended
duplicate creation.

---

## TC-CAT-007

### Title

Verify API failure handling during category search.

### Expected Result

Application should display an appropriate error state and should not
incorrectly offer duplicate creation.