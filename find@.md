# Syntax

`Find@/<Text or Variable Name>/<Search 1>/.../<Search N>`

---

# Description

Returns 1 if all search terms appear within the text, otherwise returns 0.

---

# Example 1 - Search found

Using a Message Pickup to display the result.

`/addmsgpickup $find@/Angel Rules/Angel$`

Returns:

`1`

Since "Angel" appears in the text "Angel Rules", the function returns 1.

---

# Example 2 - Search not found

Using a Message Pickup to display the result.

`/addmsgpickup $find@/Angel Rules/Test$`

Returns:

`0`

Since "Test" does not appear in the text "Angel Rules", the function returns 0.

---

# Example 3 - Multiple search terms

Using a Message Pickup to display the result.

`/addmsgpickup $find@/Angel Rules/Angel/Rules$`

Returns:

`1`

Since both "Angel" and "Rules" appear in the text, the function returns 1.

Using:

`/addmsgpickup $find@/Angel Rules/Angel/Test$`

Returns:

`0`

Since "Test" does not appear in the text, not all search terms are found and the function returns 0.