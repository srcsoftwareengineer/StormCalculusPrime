# StormCalculusPrime

Integração com DistributedLogger via CAIO session shim.

Exemplo:
```python
from caio.session import StormSession
session = StormSession("CalculusPrime", session_id="1", verbose=True)
logger = session.get_logger()
logger.info("Iniciando cálculo", sequence=42)
