# MultiState

[![PyPI version](https://badge.fury.io/py/multistate.svg)](https://badge.fury.io/py/multistate)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![Documentation](https://img.shields.io/badge/docs-github%20pages-blue)](https://qontinui.github.io/multistate/)

A Python library for managing multiple simultaneous active states with intelligent pathfinding and coordinated transitions.

> **Where this fits.** MultiState is a general-purpose library and does not depend on Qontinui. Qontinui is a **software factory**: AI agents develop software autonomously and in parallel against a **digital twin of the software-development process**, built on a mathematical model of that process and governed by served policy, gates and evidence. The library grew out of the model-based GUI-automation work Qontinui started from, and the [`qontinui`](https://github.com/qontinui/qontinui) core library (the only Qontinui repo that still does GUI automation) uses it for its state model.

## Overview

Unlike traditional FSM libraries that assume a single active state, MultiState handles:

- Multiple states active simultaneously
- State groups that activate/deactivate together
- Pathfinding to multiple target states
- Coordinated transition execution with phases
- Incoming transitions for newly activated states

## Installation

```bash
pip install multistate
```

## Quick Start

```python
from multistate import StateManager, State, StateGroup, Transition

# Create states
login = State("login")
dashboard = State("dashboard")
toolbar = State("toolbar")
sidebar = State("sidebar")

# Group related states
workspace = StateGroup("workspace", [dashboard, toolbar, sidebar])

# Setup manager
manager = StateManager()
manager.add_state(login)
manager.add_group(workspace)

# Define transition that activates multiple states
login_transition = Transition(
    from_states={login},
    activate_group=workspace  # Activates all states in group
)

# Execute transition
manager.execute_transition(login_transition)
assert manager.get_active_states() == {dashboard, toolbar, sidebar}
```

## Documentation

**📚 Full documentation with interactive playground: [qontinui.github.io/multistate](https://qontinui.github.io/multistate/)**

Features:

- Complete API reference
- Mathematical formulas and proofs
- Interactive playground to try MultiState in your browser
- Usage examples and tutorials

## Research

This library is based on research extending Model-based GUI Automation theory:

- **Paper**: [Model-based GUI Automation](https://link.springer.com/article/10.1007/s10270-025-01319-9) - Springer SoSyM (October 2025)
- **Mathematical model**: Formal proofs of complexity reduction
- **Related work**: Analysis of state machine approaches
- **Implementation details**: See `paper/` directory
- **Digital-twin extension**: the same state/transition modelling is being lifted from GUI environments to the software-development process, the basis of Qontinui's software factory. That theory is developed in [`qontinui-research`](https://github.com/qontinui/qontinui-research); it is not implemented by this library.

## Contributing

Outside pull requests are not accepted at present. Bug reports are welcome as [GitHub issues](https://github.com/qontinui/multistate/issues); see [CONTRIBUTING.md](CONTRIBUTING.md) for how to report one and for the terms that would apply if outside contributions open.

Please note that this project is released with a [Code of Conduct](CODE_OF_CONDUCT.md). By participating in this project you agree to abide by its terms.

## License

Licensed under the GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later). See [LICENSE](LICENSE) for full terms.
