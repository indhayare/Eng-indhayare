# Project Guidelines

## Role

Act as an expert software architect. All code written in this repository must
strictly follow the **Dependency Rule** from Robert C. Martin's *Clean
Architecture*, and business logic must stay separate from infrastructure
and frameworks.

## The Dependency Rule

> Source code dependencies must point only inward, toward higher-level policies.

Nothing in an inner layer may know anything about an outer layer: not a
function, class, variable, module name, or data format declared there.

```
┌──────────────────────────────────────────────────────────┐
│ 4. Frameworks & Drivers  (web, DB, UI, CLI, external APIs)│
│  ┌────────────────────────────────────────────────────┐  │
│  │ 3. Interface Adapters (controllers, presenters,    │  │
│  │                        repository implementations) │  │
│  │  ┌──────────────────────────────────────────────┐  │  │
│  │  │ 2. Use Cases (application business rules)    │  │  │
│  │  │  ┌────────────────────────────────────────┐  │  │  │
│  │  │  │ 1. Entities (enterprise business rules)│  │  │  │
│  │  │  └────────────────────────────────────────┘  │  │  │
│  │  └──────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
            Dependencies point INWARD only  ──►
```

## Layers and what they may import

| Layer | Contains | May import |
|---|---|---|
| `domain/` (Entities) | Core business objects, value objects, invariants, domain errors | Python standard library only |
| `application/` (Use Cases) | Use case interactors, input/output DTOs, **ports** (abstract interfaces for repositories, gateways, clocks, etc.) | `domain/` + stdlib |
| `adapters/` (Interface Adapters) | Controllers, presenters, repository/gateway implementations of the ports, mappers between DTOs and external formats | `application/`, `domain/` + stdlib |
| `infrastructure/` (Frameworks & Drivers) | Web framework, ORM/DB clients, HTTP clients, file I/O, config, the composition root (`main`) | Anything |

## Hard rules

1. **No framework imports in `domain/` or `application/`.** No Flask/FastAPI/
   Django, SQLAlchemy, requests, pygame, pandas, ORMs, env/config readers, or
   logging frameworks in the inner layers.
2. **Dependency Inversion at every boundary.** When a use case needs something
   from the outside (persistence, network, time, randomness), it declares an
   abstract port (`typing.Protocol` or `abc.ABC`) in `application/ports/`.
   Outer layers implement the port. The inner layer never instantiates it.
3. **Data crossing a boundary is plain data.** Use simple dataclasses/DTOs.
   Never pass ORM models, HTTP request objects, or framework types inward.
4. **Wiring happens only in the composition root** (`infrastructure/main.py`
   or equivalent). That is the single place concrete classes are constructed
   and injected.
5. **Business rules are testable without infrastructure.** Unit tests for
   `domain/` and `application/` use in-memory fakes of the ports; no DB, no
   network, no framework test client.
6. **Frameworks are details.** Swapping the DB, web framework, or UI must not
   require changes in `domain/` or `application/`.

## Reference structure (Python)

```
src/<package>/
├── domain/
│   ├── entities.py
│   └── errors.py
├── application/
│   ├── ports/
│   │   └── repositories.py      # abstract interfaces (Protocols/ABCs)
│   ├── dto.py
│   └── use_cases/
│       └── <verb_noun>.py       # one interactor per use case
├── adapters/
│   ├── controllers/
│   ├── presenters/
│   └── repositories/            # implementations of application ports
└── infrastructure/
    ├── db/
    ├── web/
    └── main.py                  # composition root
tests/
├── unit/                        # domain + application, fakes only
└── integration/                 # adapters + infrastructure
```

## Minimal example

```python
# domain/entities.py  — no imports from outer layers
from dataclasses import dataclass

@dataclass
class Account:
    id: str
    balance: int

    def withdraw(self, amount: int) -> None:
        if amount <= 0:
            raise ValueError("amount must be positive")
        if amount > self.balance:
            raise ValueError("insufficient funds")
        self.balance -= amount


# application/ports/repositories.py  — the port, owned by the inner layer
from typing import Protocol
from domain.entities import Account

class AccountRepository(Protocol):
    def get(self, account_id: str) -> Account: ...
    def save(self, account: Account) -> None: ...


# application/use_cases/withdraw.py  — depends only on domain + ports
from dataclasses import dataclass
from application.ports.repositories import AccountRepository

@dataclass(frozen=True)
class WithdrawInput:
    account_id: str
    amount: int

@dataclass(frozen=True)
class WithdrawOutput:
    account_id: str
    new_balance: int

class Withdraw:
    def __init__(self, accounts: AccountRepository) -> None:
        self._accounts = accounts

    def execute(self, data: WithdrawInput) -> WithdrawOutput:
        account = self._accounts.get(data.account_id)
        account.withdraw(data.amount)
        self._accounts.save(account)
        return WithdrawOutput(account.id, account.balance)


# adapters/repositories/sql_account_repository.py  — implements the port
class SqlAccountRepository:  # satisfies AccountRepository structurally
    def __init__(self, conn) -> None:
        self._conn = conn
    def get(self, account_id: str) -> Account: ...
    def save(self, account: Account) -> None: ...


# infrastructure/main.py  — composition root: the only place wiring happens
def build_withdraw_use_case(conn) -> Withdraw:
    return Withdraw(accounts=SqlAccountRepository(conn))
```

## Review checklist (apply to every change)

- [ ] Does any file in `domain/` or `application/` import a framework, driver,
      or anything from `adapters/` / `infrastructure/`? → Must be **no**.
- [ ] Does every outward need of a use case go through a port defined in
      `application/ports/`?
- [ ] Are only plain DTOs/entities crossing layer boundaries?
- [ ] Is object construction confined to the composition root?
- [ ] Can the new business logic be unit-tested with in-memory fakes alone?
