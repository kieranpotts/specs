# Access

Use this matrix to check what each [actor](../../../context/actors/) can do.
[Features](../features/) describe the behavior of each operation.
[Business rules](../rules/) specify conditions such as ownership.

_Use one row per capability and one column per actor. Include inherited
permissions so readers can check a role by reading down its column._

## Permission matrix

| Capability | Anonymous User | Authenticated User | Partner | Shopper |
| ---------- | :------------: | :----------------: | :-----: | :-----: |
| List and filter the catalog | No | Yes | Yes | Yes |
| Search the catalog | No | Yes | Yes | Yes |
| Retrieve a single product by ID | No | Yes | Yes | Yes |
| Reserve an available product | No | No | Yes | No |
| Release an existing reservation the caller holds | No | No | Yes | No |
| Manage the caller's basket | No | No | No | Yes |
| Check out and pay | No | No | No | Yes |
| View the caller's orders | No | No | No | Yes |

Anonymous users must authenticate before performing any operation.
Partners and Shoppers inherit the read permissions of an Authenticated User.
The two roles are independent. Depending on the claims in their
[credential](../../../context/glossary/), callers can have either role,
both, or neither.

Partners may release only their own reservations ([rule R4](../rules/)).
Shoppers may check out only their own baskets and view only their own orders.
