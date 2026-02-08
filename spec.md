# Copy Trading System - Unified Specification

## Overview

Real-time whale/smart money wallet monitoring system with web dashboard. Tracks positions on Hyperliquid and Solana DEX, generates copy signals, displays through professional trading terminal UI.

**Architecture**: Headless core service → FastAPI bridge → React dashboard

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              BROWSER                                         │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │  React + TypeScript + TailwindCSS                                      │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐    │  │
│  │  │Dashboard │ │ Targets  │ │ Signals  │ │Analytics │ │ Settings │    │  │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘    │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                    │                                         │
│                         WebSocket ─┼─ REST API                              │
└────────────────────────────────────┼─────────────────────────────────────────┘
                                     │
┌────────────────────────────────────┼─────────────────────────────────────────┐
│                                    ▼                                         │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                         FastAPI Backend                                │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐         │  │
│  │  │ WebSocket  │ │  REST API  │ │  Services  │ │  Database  │         │  │
│  │  │  Manager   │ │   Routes   │ │   Layer    │ │  (SQLite)  │         │  │
│  │  └────────────┘ └────────────┘ └────────────┘ └────────────┘         │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                    │                                         │
│                                    ▼                                         │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                      Core Service Layer                                │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐         │  │
│  │  │  Wallet    │ │  Signal    │ │  Signal    │ │ Performance│         │  │
│  │  │  Monitors  │ │ Aggregator │ │   Router   │ │  Tracker   │         │  │
│  │  └────────────┘ └────────────┘ └────────────┘ └────────────┘         │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                  SERVER                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Directory Structure

```
copy-trading/
├── docker-compose.yml
├── Dockerfile
├── config.yaml
├── requirements.txt
├── package.json
│
├── core/                          # Headless service layer
│   ├── __init__.py
│   ├── models.py                  # Shared data models
│   ├── interfaces.py              # Abstract base classes
│   ├── aggregator.py              # Signal aggregation logic
│   ├── router.py                  # Output routing
│   └── tracker.py                 # Performance tracking
│
├── monitors/                      # Wallet monitoring implementations
│   ├── __init__.py
│   ├── factory.py
│   ├── hyperliquid.py
│   └── solana.py
│
├── adapters/                      # Output adapters
│   ├── __init__.py
│   ├── base.py
│   └── implementations.py
│
├── backend/                       # FastAPI application
│   ├── __init__.py
│   ├── main.py
│   ├── database/
│   │   ├── __init__.py
│   │   ├── connection.py
│   │   └── models.py
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── targets.py
│   │   ├── signals.py
│   │   ├── analytics.py
│   │   └── system.py
│   └── services/
│       ├── __init__.py
│       ├── websocket_manager.py
│       ├── core_bridge.py
│       └── wallet_validator.py
│
├── frontend/                      # React application
│   ├── index.html
│   ├── package.json
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   ├── tsconfig.json
│   └── src/
│       ├── main.tsx
│       ├── App.tsx
│       ├── index.css
│       ├── api/
│       │   ├── client.ts
│       │   ├── targets.ts
│       │   ├── signals.ts
│       │   └── analytics.ts
│       ├── hooks/
│       │   ├── useWebSocket.ts
│       │   ├── useTargets.ts
│       │   └── useSignals.ts
│       ├── stores/
│       │   ├── signalStore.ts
│       │   └── targetStore.ts
│       ├── components/
│       │   ├── layout/
│       │   │   ├── Layout.tsx
│       │   │   ├── Sidebar.tsx
│       │   │   └── Header.tsx
│       │   ├── signals/
│       │   │   ├── SignalCard.tsx
│       │   │   ├── SignalFeed.tsx
│       │   │   └── SignalTable.tsx
│       │   ├── targets/
│       │   │   ├── TargetCard.tsx
│       │   │   ├── TargetList.tsx
│       │   │   ├── AddTargetModal.tsx
│       │   │   └── TargetDetail.tsx
│       │   ├── analytics/
│       │   │   ├── PerformanceChart.tsx
│       │   │   ├── Leaderboard.tsx
│       │   │   └── AssetBreakdown.tsx
│       │   └── common/
│       │       ├── Badge.tsx
│       │       ├── Button.tsx
│       │       ├── Card.tsx
│       │       ├── Modal.tsx
│       │       └── Table.tsx
│       ├── pages/
│       │   ├── Dashboard.tsx
│       │   ├── Targets.tsx
│       │   ├── Signals.tsx
│       │   ├── Analytics.tsx
│       │   └── Settings.tsx
│       ├── types/
│       │   └── index.ts
│       └── utils/
│           ├── format.ts
│           └── constants.ts
│
├── integration/                   # External system integration
│   ├── __init__.py
│   └── interface.py
│
└── data/                          # Persistent storage
    ├── copy_trading.db
    ├── performance.json
    └── signals.jsonl
```

---

# PART 1: CORE SERVICE LAYER

## 1.1 Data Models

```python
# core/models.py

from dataclasses import dataclass, field, asdict
from datetime import datetime
from enum import Enum
from typing import Optional, Any
import json

class Platform(Enum):
    HYPERLIQUID = "hyperliquid"
    SOLANA_DEX = "solana_dex"

class TraderStyle(Enum):
    SCALPER = "scalper"        # <4hr holds
    SWING = "swing"            # 4hr-7d holds  
    POSITION = "position"      # >7d holds

class Direction(Enum):
    LONG = "long"
    SHORT = "short"
    CLOSE = "close"

class SignalStrength(Enum):
    WEAK = 1
    MODERATE = 2
    STRONG = 3

@dataclass
class CopyTarget:
    """Wallet to monitor for copy signals."""
    address: str
    alias: str
    platform: Platform
    style: TraderStyle
    weight: float = 0.5
    min_position_usd: float = 5000
    track_assets: list[str] = field(default_factory=lambda: ["*"])
    enabled: bool = True
    tags: list[str] = field(default_factory=list)
    notes: Optional[str] = None
    
    # Performance (populated by tracker)
    total_trades: int = 0
    win_rate: float = 0.0
    avg_pnl_pct: float = 0.0
    last_active: Optional[datetime] = None
    
    def to_dict(self) -> dict:
        d = asdict(self)
        d['platform'] = self.platform.value
        d['style'] = self.style.value
        d['last_active'] = self.last_active.isoformat() if self.last_active else None
        return d

@dataclass
class PositionChange:
    """Raw position change detected from wallet."""
    target: CopyTarget
    asset: str
    direction: Direction
    size_usd: float
    entry_price: float
    leverage: Optional[float]
    timestamp: datetime
    tx_hash: str
    
    is_new: bool = False
    is_add: bool = False
    is_reduce: bool = False
    is_close: bool = False
    previous_size_usd: Optional[float] = None
    
    def to_dict(self) -> dict:
        return {
            "target_alias": self.target.alias,
            "target_address": self.target.address,
            "asset": self.asset,
            "direction": self.direction.value,
            "size_usd": self.size_usd,
            "entry_price": self.entry_price,
            "leverage": self.leverage,
            "timestamp": self.timestamp.isoformat(),
            "tx_hash": self.tx_hash,
            "is_new": self.is_new,
            "is_add": self.is_add,
            "is_reduce": self.is_reduce,
            "is_close": self.is_close
        }

@dataclass
class CopySignal:
    """Aggregated, actionable signal output."""
    id: str
    asset: str
    direction: Direction
    strength: SignalStrength
    confidence: float
    
    source_count: int
    primary_source: str
    sources: list[str]
    
    avg_entry_price: float
    total_size_usd: float
    avg_leverage: Optional[float]
    
    timestamp: datetime
    expires_at: datetime
    
    tags: list[str] = field(default_factory=list)
    raw_changes: list[dict] = field(default_factory=list)
    
    @property
    def is_expired(self) -> bool:
        return datetime.utcnow() > self.expires_at
    
    @property
    def age_seconds(self) -> float:
        return (datetime.utcnow() - self.timestamp).total_seconds()
    
    def to_dict(self) -> dict:
        return {
            "id": self.id,
            "asset": self.asset,
            "direction": self.direction.value,
            "strength": self.strength.name,
            "strength_value": self.strength.value,
            "confidence": round(self.confidence, 3),
            "source_count": self.source_count,
            "primary_source": self.primary_source,
            "sources": self.sources,
            "avg_entry_price": self.avg_entry_price,
            "total_size_usd": self.total_size_usd,
            "avg_leverage": self.avg_leverage,
            "timestamp": self.timestamp.isoformat(),
            "expires_at": self.expires_at.isoformat(),
            "age_seconds": self.age_seconds,
            "is_expired": self.is_expired,
            "tags": self.tags
        }
    
    def to_json(self) -> str:
        return json.dumps(self.to_dict(), indent=2)
```

## 1.2 Monitor Interface

```python
# core/interfaces.py

from abc import ABC, abstractmethod
from typing import Callable, Awaitable, Any

class IWalletMonitor(ABC):
    """Interface for wallet monitoring implementations."""
    
    @abstractmethod
    async def start(self) -> None:
        pass
    
    @abstractmethod
    async def stop(self) -> None:
        pass
    
    @abstractmethod
    def subscribe(self, callback: Callable[[PositionChange], Awaitable[None]]) -> None:
        pass
    
    @abstractmethod
    async def get_positions(self, address: str) -> dict[str, Any]:
        pass
    
    @abstractmethod
    async def health_check(self) -> bool:
        pass
```

## 1.3 Hyperliquid Monitor

```python
# monitors/hyperliquid.py

import asyncio
import aiohttp
from datetime import datetime
from typing import Optional
from core.models import *
from core.interfaces import IWalletMonitor

class HyperliquidMonitor(IWalletMonitor):
    """
    Monitors Hyperliquid wallets for position changes.
    API: POST https://api.hyperliquid.xyz/info
    """
    
    BASE_URL = "https://api.hyperliquid.xyz/info"
    
    def __init__(self, targets: list[CopyTarget], poll_interval: float = 3.0):
        self.targets = {t.address: t for t in targets 
                        if t.platform == Platform.HYPERLIQUID and t.enabled}
        self.poll_interval = poll_interval
        self.position_cache: dict[str, dict] = {}
        self.callbacks: list = []
        self._running = False
        self._session: Optional[aiohttp.ClientSession] = None
    
    async def start(self):
        self._running = True
        self._session = aiohttp.ClientSession()
        
        while self._running:
            tasks = [self._poll_wallet(addr, target) 
                     for addr, target in self.targets.items()]
            await asyncio.gather(*tasks, return_exceptions=True)
            await asyncio.sleep(self.poll_interval)
    
    async def stop(self):
        self._running = False
        if self._session:
            await self._session.close()
    
    def subscribe(self, callback):
        self.callbacks.append(callback)
    
    async def get_positions(self, address: str) -> dict:
        return await self._fetch_positions(address)
    
    async def health_check(self) -> bool:
        try:
            await self._fetch_positions("0x0000000000000000000000000000000000000000")
            return True
        except:
            return False
    
    async def _poll_wallet(self, address: str, target: CopyTarget):
        try:
            current = await self._fetch_positions(address)
            cached = self.position_cache.get(address, {})
            changes = self._diff_positions(target, cached, current)
            self.position_cache[address] = current
            
            for change in changes:
                await self._emit(change)
        except Exception as e:
            print(f"[HL Monitor] Error polling {target.alias}: {e}")
    
    async def _fetch_positions(self, address: str) -> dict:
        payload = {"type": "clearinghouseState", "user": address}
        
        async with self._session.post(self.BASE_URL, json=payload) as resp:
            if resp.status != 200:
                raise Exception(f"API error: {resp.status}")
            
            data = await resp.json()
            positions = {}
            
            for pos in data.get("assetPositions", []):
                asset = pos["position"]["coin"]
                size = float(pos["position"]["szi"])
                
                if size == 0:
                    continue
                    
                positions[asset] = {
                    "size": size,
                    "direction": "long" if size > 0 else "short",
                    "entry_price": float(pos["position"]["entryPx"]),
                    "unrealized_pnl": float(pos["position"]["unrealizedPnl"]),
                    "leverage": float(pos["position"].get("leverage", {}).get("value", 1)),
                    "margin_used": float(pos["position"]["marginUsed"]),
                    "liquidation_price": pos["position"].get("liquidationPx")
                }
            
            return positions
    
    def _diff_positions(self, target: CopyTarget, 
                        cached: dict, current: dict) -> list[PositionChange]:
        changes = []
        all_assets = set(cached.keys()) | set(current.keys())
        
        for asset in all_assets:
            if target.track_assets != ["*"] and asset not in target.track_assets:
                continue
            
            old_pos = cached.get(asset)
            new_pos = current.get(asset)
            
            old_size_usd = abs(old_pos["size"] * old_pos["entry_price"]) if old_pos else 0
            new_size_usd = abs(new_pos["size"] * new_pos["entry_price"]) if new_pos else 0
            
            if new_size_usd < target.min_position_usd and old_size_usd < target.min_position_usd:
                continue
            
            change = None
            
            # New position
            if not old_pos and new_pos:
                change = PositionChange(
                    target=target, asset=asset,
                    direction=Direction.LONG if new_pos["size"] > 0 else Direction.SHORT,
                    size_usd=new_size_usd,
                    entry_price=new_pos["entry_price"],
                    leverage=new_pos["leverage"],
                    timestamp=datetime.utcnow(),
                    tx_hash="", is_new=True
                )
            
            # Position closed
            elif old_pos and not new_pos:
                change = PositionChange(
                    target=target, asset=asset,
                    direction=Direction.CLOSE,
                    size_usd=0,
                    entry_price=old_pos["entry_price"],
                    leverage=old_pos["leverage"],
                    timestamp=datetime.utcnow(),
                    tx_hash="", is_close=True,
                    previous_size_usd=old_size_usd
                )
            
            # Position modified
            elif old_pos and new_pos:
                size_delta = new_size_usd - old_size_usd
                if abs(size_delta) / max(old_size_usd, 1) > 0.1:
                    change = PositionChange(
                        target=target, asset=asset,
                        direction=Direction.LONG if new_pos["size"] > 0 else Direction.SHORT,
                        size_usd=new_size_usd,
                        entry_price=new_pos["entry_price"],
                        leverage=new_pos["leverage"],
                        timestamp=datetime.utcnow(),
                        tx_hash="",
                        is_add=size_delta > 0,
                        is_reduce=size_delta < 0,
                        previous_size_usd=old_size_usd
                    )
            
            if change:
                changes.append(change)
        
        return changes
    
    async def _emit(self, change: PositionChange):
        for callback in self.callbacks:
            try:
                await callback(change)
            except Exception as e:
                print(f"[HL Monitor] Callback error: {e}")
```

## 1.4 Solana Monitor (Stub)

```python
# monitors/solana.py

from core.interfaces import IWalletMonitor

class SolanaMonitor(IWalletMonitor):
    """
    Solana DEX wallet monitor - stub for implementation.
    
    Options:
    1. Helius Webhooks (recommended)
    2. Birdeye Wallet API
    3. Direct RPC
    """
    
    def __init__(self, targets: list, poll_interval: float = 5.0):
        self.targets = targets
        self.poll_interval = poll_interval
        self.callbacks = []
        self._running = False
    
    async def start(self):
        raise NotImplementedError("Solana monitor not yet implemented")
    
    async def stop(self):
        self._running = False
    
    def subscribe(self, callback):
        self.callbacks.append(callback)
    
    async def get_positions(self, address: str) -> dict:
        raise NotImplementedError()
    
    async def health_check(self) -> bool:
        return False
```

## 1.5 Monitor Factory

```python
# monitors/factory.py

from core.models import Platform, CopyTarget
from core.interfaces import IWalletMonitor
from monitors.hyperliquid import HyperliquidMonitor
from monitors.solana import SolanaMonitor

def create_monitors(targets: list[CopyTarget], config: dict) -> list[IWalletMonitor]:
    monitors = []
    
    hl_targets = [t for t in targets if t.platform == Platform.HYPERLIQUID]
    sol_targets = [t for t in targets if t.platform == Platform.SOLANA_DEX]
    
    if hl_targets:
        monitors.append(HyperliquidMonitor(
            targets=hl_targets,
            poll_interval=config.get("hyperliquid_poll_interval", 3.0)
        ))
    
    if sol_targets:
        monitors.append(SolanaMonitor(
            targets=sol_targets,
            poll_interval=config.get("solana_poll_interval", 5.0)
        ))
    
    return monitors
```

## 1.6 Signal Aggregator

```python
# core/aggregator.py

import uuid
from collections import defaultdict
from datetime import datetime, timedelta
from typing import Optional, Callable, Awaitable
from core.models import *

class SignalAggregator:
    """
    Aggregates raw PositionChanges into actionable CopySignals.
    Handles time-window grouping, multi-source consensus, conflict resolution.
    """
    
    def __init__(self,
                 window_seconds: int = 60,
                 signal_ttl_seconds: int = 300,
                 min_sources_for_strong: int = 2,
                 min_size_for_strong: float = 50000):
        self.window = window_seconds
        self.ttl = signal_ttl_seconds
        self.min_strong_sources = min_sources_for_strong
        self.min_strong_size = min_size_for_strong
        
        self.pending: dict[str, list[PositionChange]] = defaultdict(list)
        self.recent_signals: dict[str, CopySignal] = {}
        self.callbacks: list = []
    
    def subscribe(self, callback: Callable[[CopySignal], Awaitable[None]]):
        self.callbacks.append(callback)
    
    async def ingest(self, change: PositionChange) -> Optional[CopySignal]:
        asset = change.asset
        self.pending[asset].append(change)
        
        cutoff = datetime.utcnow() - timedelta(seconds=self.window)
        self.pending[asset] = [c for c in self.pending[asset] if c.timestamp > cutoff]
        
        signal = self._try_generate(asset)
        if signal:
            await self._emit(signal)
            return signal
        return None
    
    def _try_generate(self, asset: str) -> Optional[CopySignal]:
        changes = self.pending[asset]
        if not changes:
            return None
        
        by_direction = defaultdict(list)
        for c in changes:
            by_direction[c.direction].append(c)
        
        # Conflict check
        if by_direction[Direction.LONG] and by_direction[Direction.SHORT]:
            return None
        
        if by_direction[Direction.CLOSE] and not (by_direction[Direction.LONG] or by_direction[Direction.SHORT]):
            return self._build_signal(Direction.CLOSE, by_direction[Direction.CLOSE])
        elif by_direction[Direction.LONG]:
            return self._build_signal(Direction.LONG, by_direction[Direction.LONG])
        elif by_direction[Direction.SHORT]:
            return self._build_signal(Direction.SHORT, by_direction[Direction.SHORT])
        return None
    
    def _build_signal(self, direction: Direction, changes: list[PositionChange]) -> CopySignal:
        seen_sources = set()
        unique_changes = []
        for c in changes:
            if c.target.alias not in seen_sources:
                seen_sources.add(c.target.alias)
                unique_changes.append(c)
        
        source_count = len(unique_changes)
        total_size = sum(c.size_usd for c in unique_changes)
        
        if source_count >= self.min_strong_sources and total_size >= self.min_strong_size:
            strength = SignalStrength.STRONG
        elif source_count > 1 or total_size >= self.min_strong_size / 2:
            strength = SignalStrength.MODERATE
        else:
            strength = SignalStrength.WEAK
        
        confidence = self._calculate_confidence(unique_changes)
        
        total_size_for_avg = sum(c.size_usd for c in unique_changes if c.size_usd > 0)
        if total_size_for_avg > 0:
            avg_entry = sum(c.entry_price * c.size_usd for c in unique_changes) / total_size_for_avg
        else:
            avg_entry = unique_changes[0].entry_price
        
        leverages = [c.leverage for c in unique_changes if c.leverage]
        avg_leverage = sum(leverages) / len(leverages) if leverages else None
        
        primary = max(unique_changes, key=lambda c: c.target.weight)
        
        all_tags = set()
        for c in unique_changes:
            all_tags.update(c.target.tags)
        
        signal = CopySignal(
            id=str(uuid.uuid4())[:8],
            asset=unique_changes[0].asset,
            direction=direction,
            strength=strength,
            confidence=confidence,
            source_count=source_count,
            primary_source=primary.target.alias,
            sources=[c.target.alias for c in unique_changes],
            avg_entry_price=avg_entry,
            total_size_usd=total_size,
            avg_leverage=avg_leverage,
            timestamp=datetime.utcnow(),
            expires_at=datetime.utcnow() + timedelta(seconds=self.ttl),
            tags=list(all_tags),
            raw_changes=[c.to_dict() for c in unique_changes]
        )
        
        self.pending[signal.asset] = []
        self.recent_signals[f"{signal.asset}:{signal.direction.value}"] = signal
        return signal
    
    def _calculate_confidence(self, changes: list[PositionChange]) -> float:
        if not changes:
            return 0.0
        
        total_weight = sum(c.target.weight for c in changes)
        base_confidence = total_weight / len(changes)
        source_bonus = min((len(changes) - 1) * 0.1, 0.3)
        high_performers = [c for c in changes if c.target.win_rate > 0.55]
        performance_bonus = len(high_performers) * 0.05
        
        return min(base_confidence + source_bonus + performance_bonus, 1.0)
    
    async def _emit(self, signal: CopySignal):
        for callback in self.callbacks:
            try:
                await callback(signal)
            except Exception as e:
                print(f"[Aggregator] Callback error: {e}")
```

## 1.7 Output Adapters

```python
# adapters/base.py

from abc import ABC, abstractmethod
from core.models import CopySignal

class IOutputAdapter(ABC):
    @abstractmethod
    async def emit(self, signal: CopySignal) -> bool:
        pass
    
    @abstractmethod
    async def start(self) -> None:
        pass
    
    @abstractmethod
    async def stop(self) -> None:
        pass
    
    @abstractmethod
    def name(self) -> str:
        pass


# adapters/implementations.py

import asyncio
import aiohttp
import json
from datetime import datetime
from pathlib import Path
from typing import Optional
from adapters.base import IOutputAdapter
from core.models import CopySignal

class ConsoleAdapter(IOutputAdapter):
    def __init__(self, verbose: bool = False):
        self.verbose = verbose
    
    async def emit(self, signal: CopySignal) -> bool:
        icon = {"long": "🟢", "short": "🔴", "close": "⚪"}[signal.direction.value]
        print(f"\n{icon} SIGNAL [{signal.id}] {signal.asset} {signal.direction.value.upper()}")
        print(f"   Strength: {signal.strength.name} | Confidence: {signal.confidence:.2f}")
        print(f"   Sources: {signal.sources} | Size: ${signal.total_size_usd:,.0f}")
        return True
    
    async def start(self): pass
    async def stop(self): pass
    def name(self) -> str: return "console"


class WebhookAdapter(IOutputAdapter):
    def __init__(self, url: str, headers: Optional[dict] = None, timeout: float = 10.0):
        self.url = url
        self.headers = headers or {"Content-Type": "application/json"}
        self.timeout = timeout
        self._session: Optional[aiohttp.ClientSession] = None
    
    async def emit(self, signal: CopySignal) -> bool:
        try:
            async with self._session.post(
                self.url, json=signal.to_dict(), headers=self.headers,
                timeout=aiohttp.ClientTimeout(total=self.timeout)
            ) as resp:
                return resp.status < 400
        except Exception as e:
            print(f"[Webhook] Error: {e}")
            return False
    
    async def start(self):
        self._session = aiohttp.ClientSession()
    
    async def stop(self):
        if self._session:
            await self._session.close()
    
    def name(self) -> str: return f"webhook:{self.url[:30]}"


class FileAdapter(IOutputAdapter):
    def __init__(self, path: str, rotate_daily: bool = True):
        self.base_path = Path(path)
        self.rotate_daily = rotate_daily
        self._current_date: Optional[str] = None
    
    def _get_path(self) -> Path:
        if self.rotate_daily:
            date_str = datetime.utcnow().strftime("%Y-%m-%d")
            return self.base_path.parent / f"{self.base_path.stem}_{date_str}{self.base_path.suffix}"
        return self.base_path
    
    async def emit(self, signal: CopySignal) -> bool:
        try:
            path = self._get_path()
            path.parent.mkdir(parents=True, exist_ok=True)
            with open(path, "a") as f:
                f.write(json.dumps(signal.to_dict()) + "\n")
            return True
        except Exception as e:
            print(f"[File] Error: {e}")
            return False
    
    async def start(self): pass
    async def stop(self): pass
    def name(self) -> str: return f"file:{self.base_path}"


class CallbackAdapter(IOutputAdapter):
    def __init__(self, callback, name: str = "callback"):
        self._callback = callback
        self._name = name
    
    async def emit(self, signal: CopySignal) -> bool:
        try:
            result = await self._callback(signal)
            return result if isinstance(result, bool) else True
        except Exception as e:
            print(f"[Callback:{self._name}] Error: {e}")
            return False
    
    async def start(self): pass
    async def stop(self): pass
    def name(self) -> str: return f"callback:{self._name}"


class TelegramAdapter(IOutputAdapter):
    def __init__(self, bot_token: str, chat_id: str):
        self.bot_token = bot_token
        self.chat_id = chat_id
        self._session: Optional[aiohttp.ClientSession] = None
    
    async def emit(self, signal: CopySignal) -> bool:
        icon = {"long": "🟢", "short": "🔴", "close": "⚪"}[signal.direction.value]
        text = (
            f"{icon} <b>{signal.asset} {signal.direction.value.upper()}</b>\n"
            f"Strength: {signal.strength.name} | Conf: {signal.confidence:.2f}\n"
            f"Sources: {', '.join(signal.sources)}\n"
            f"Size: ${signal.total_size_usd:,.0f} | Entry: ${signal.avg_entry_price:,.2f}"
        )
        
        url = f"https://api.telegram.org/bot{self.bot_token}/sendMessage"
        try:
            async with self._session.post(url, json={
                "chat_id": self.chat_id, "text": text, "parse_mode": "HTML"
            }) as resp:
                return resp.status == 200
        except Exception as e:
            print(f"[Telegram] Error: {e}")
            return False
    
    async def start(self):
        self._session = aiohttp.ClientSession()
    
    async def stop(self):
        if self._session:
            await self._session.close()
    
    def name(self) -> str: return "telegram"
```

## 1.8 Signal Router

```python
# core/router.py

import asyncio
from typing import Optional
from adapters.base import IOutputAdapter
from core.models import CopySignal, SignalStrength

class SignalRouter:
    """Routes signals to adapters based on filters."""
    
    def __init__(self):
        self.adapters: list[tuple[IOutputAdapter, dict]] = []
    
    def add_adapter(self, 
                    adapter: IOutputAdapter,
                    min_strength: SignalStrength = SignalStrength.WEAK,
                    assets: Optional[list[str]] = None,
                    tags: Optional[list[str]] = None):
        filters = {"min_strength": min_strength, "assets": assets, "tags": tags}
        self.adapters.append((adapter, filters))
    
    async def start(self):
        for adapter, _ in self.adapters:
            await adapter.start()
    
    async def stop(self):
        for adapter, _ in self.adapters:
            await adapter.stop()
    
    async def route(self, signal: CopySignal):
        tasks = []
        for adapter, filters in self.adapters:
            if self._matches(signal, filters):
                tasks.append(self._safe_emit(adapter, signal))
        
        if tasks:
            results = await asyncio.gather(*tasks)
            success = sum(1 for r in results if r)
            if success < len(tasks):
                print(f"[Router] {success}/{len(tasks)} adapters succeeded")
    
    def _matches(self, signal: CopySignal, filters: dict) -> bool:
        if signal.strength.value < filters["min_strength"].value:
            return False
        if filters["assets"] and signal.asset not in filters["assets"]:
            return False
        if filters["tags"] and not any(t in signal.tags for t in filters["tags"]):
            return False
        return True
    
    async def _safe_emit(self, adapter: IOutputAdapter, signal: CopySignal) -> bool:
        try:
            return await adapter.emit(signal)
        except Exception as e:
            print(f"[Router] {adapter.name()} failed: {e}")
            return False
```

## 1.9 Performance Tracker

```python
# core/tracker.py

import json
from dataclasses import dataclass, asdict
from datetime import datetime
from pathlib import Path
from typing import Optional
from core.models import CopySignal, CopyTarget

@dataclass
class TrackedSignal:
    signal_id: str
    asset: str
    direction: str
    entry_price: float
    timestamp: datetime
    sources: list[str]
    strength: str
    confidence: float
    
    exit_price: Optional[float] = None
    exit_timestamp: Optional[datetime] = None
    pnl_percent: Optional[float] = None
    outcome: Optional[str] = None

class PerformanceTracker:
    """Tracks signal outcomes and maintains source statistics."""
    
    def __init__(self, storage_path: str = "data/performance.json"):
        self.storage_path = Path(storage_path)
        self.open_signals: dict[str, TrackedSignal] = {}
        self.closed_signals: list[TrackedSignal] = []
        self.source_stats: dict[str, dict] = {}
        self._load()
    
    def record_signal(self, signal: CopySignal):
        tracked = TrackedSignal(
            signal_id=signal.id,
            asset=signal.asset,
            direction=signal.direction.value,
            entry_price=signal.avg_entry_price,
            timestamp=signal.timestamp,
            sources=signal.sources,
            strength=signal.strength.name,
            confidence=signal.confidence
        )
        self.open_signals[signal.id] = tracked
        self._save()
    
    def record_outcome(self, signal_id: str, exit_price: float):
        if signal_id not in self.open_signals:
            return
        
        tracked = self.open_signals.pop(signal_id)
        tracked.exit_price = exit_price
        tracked.exit_timestamp = datetime.utcnow()
        
        if tracked.direction == "long":
            tracked.pnl_percent = ((exit_price - tracked.entry_price) / tracked.entry_price) * 100
        else:
            tracked.pnl_percent = ((tracked.entry_price - exit_price) / tracked.entry_price) * 100
        
        tracked.outcome = "win" if tracked.pnl_percent > 0.5 else "loss" if tracked.pnl_percent < -0.5 else "breakeven"
        
        self.closed_signals.append(tracked)
        for source in tracked.sources:
            self._update_stats(source, tracked)
        self._save()
    
    def _update_stats(self, alias: str, tracked: TrackedSignal):
        if alias not in self.source_stats:
            self.source_stats[alias] = {"total": 0, "wins": 0, "losses": 0, "total_pnl_pct": 0.0}
        
        stats = self.source_stats[alias]
        stats["total"] += 1
        stats["total_pnl_pct"] += tracked.pnl_percent or 0
        if tracked.outcome == "win":
            stats["wins"] += 1
        elif tracked.outcome == "loss":
            stats["losses"] += 1
    
    def get_source_stats(self, alias: str) -> dict:
        if alias not in self.source_stats:
            return {"error": "no_data"}
        stats = self.source_stats[alias]
        total = stats["total"]
        return {
            "total_signals": total,
            "win_rate": stats["wins"] / total if total > 0 else 0,
            "avg_pnl_pct": stats["total_pnl_pct"] / total if total > 0 else 0
        }
    
    def get_all_stats(self) -> dict:
        return {alias: self.get_source_stats(alias) for alias in self.source_stats}
    
    def update_targets(self, targets: list[CopyTarget]):
        for target in targets:
            if target.alias in self.source_stats:
                stats = self.source_stats[target.alias]
                total = stats["total"]
                if total >= 5:
                    target.total_trades = total
                    target.win_rate = stats["wins"] / total
                    target.avg_pnl_pct = stats["total_pnl_pct"] / total
    
    def _save(self):
        self.storage_path.parent.mkdir(parents=True, exist_ok=True)
        state = {
            "open_signals": {k: asdict(v) for k, v in self.open_signals.items()},
            "closed_signals": [asdict(s) for s in self.closed_signals[-500:]],
            "source_stats": self.source_stats
        }
        with open(self.storage_path, "w") as f:
            json.dump(state, f, indent=2, default=str)
    
    def _load(self):
        if not self.storage_path.exists():
            return
        try:
            with open(self.storage_path) as f:
                state = json.load(f)
                self.source_stats = state.get("source_stats", {})
        except Exception as e:
            print(f"[Tracker] Load failed: {e}")
```

## 1.10 Verification Gate - Core Service

- [ ] Models serialize/deserialize correctly
- [ ] HyperliquidMonitor fetches positions
- [ ] Diff logic detects open/close/modify
- [ ] Aggregator generates signals with correct strength
- [ ] Router filters and forwards correctly
- [ ] Tracker persists and updates stats

---

# PART 2: FASTAPI BACKEND

## 2.1 Database Models

```python
# backend/database/models.py

from sqlalchemy import Column, Integer, String, Float, Boolean, DateTime, JSON
from sqlalchemy.ext.declarative import declarative_base
from datetime import datetime

Base = declarative_base()

class Target(Base):
    __tablename__ = "targets"
    
    id = Column(Integer, primary_key=True)
    address = Column(String, unique=True, nullable=False, index=True)
    alias = Column(String, unique=True, nullable=False)
    platform = Column(String, nullable=False)
    style = Column(String, default="swing")
    weight = Column(Float, default=0.5)
    min_position_usd = Column(Float, default=5000)
    track_assets = Column(JSON, default=["*"])
    tags = Column(JSON, default=[])
    notes = Column(String, nullable=True)
    enabled = Column(Boolean, default=True)
    
    total_trades = Column(Integer, default=0)
    wins = Column(Integer, default=0)
    losses = Column(Integer, default=0)
    total_pnl_pct = Column(Float, default=0.0)
    avg_pnl_pct = Column(Float, default=0.0)
    win_rate = Column(Float, default=0.0)
    last_active = Column(DateTime, nullable=True)
    
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)

class Signal(Base):
    __tablename__ = "signals"
    
    id = Column(Integer, primary_key=True)
    signal_id = Column(String, unique=True, nullable=False, index=True)
    asset = Column(String, nullable=False, index=True)
    direction = Column(String, nullable=False)
    strength = Column(String, nullable=False)
    confidence = Column(Float, nullable=False)
    
    source_count = Column(Integer)
    primary_source = Column(String)
    sources = Column(JSON)
    
    avg_entry_price = Column(Float)
    total_size_usd = Column(Float)
    avg_leverage = Column(Float, nullable=True)
    
    timestamp = Column(DateTime, nullable=False, index=True)
    expires_at = Column(DateTime)
    
    status = Column(String, default="open")
    exit_price = Column(Float, nullable=True)
    exit_timestamp = Column(DateTime, nullable=True)
    pnl_pct = Column(Float, nullable=True)
    outcome = Column(String, nullable=True)
    
    raw_data = Column(JSON)

class SystemStatus(Base):
    __tablename__ = "system_status"
    
    id = Column(Integer, primary_key=True)
    component = Column(String, unique=True)
    status = Column(String)
    last_check = Column(DateTime)
    error_message = Column(String, nullable=True)
    metrics = Column(JSON, default={})
```

## 2.2 Database Connection

```python
# backend/database/connection.py

from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
import os

DATABASE_URL = os.getenv("DATABASE_URL", "sqlite:///./data/copy_trading.db")

engine = create_engine(DATABASE_URL, connect_args={"check_same_thread": False})
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

## 2.3 FastAPI Main Application

```python
# backend/main.py

from fastapi import FastAPI, WebSocket, WebSocketDisconnect
from fastapi.middleware.cors import CORSMiddleware
from fastapi.staticfiles import StaticFiles
from contextlib import asynccontextmanager
import asyncio

from backend.database.connection import engine
from backend.database.models import Base
from backend.routers import targets, signals, analytics, system
from backend.services.websocket_manager import WebSocketManager
from backend.services.core_bridge import CoreBridge

ws_manager = WebSocketManager()
core_bridge: CoreBridge = None

@asynccontextmanager
async def lifespan(app: FastAPI):
    global core_bridge
    Base.metadata.create_all(bind=engine)
    
    core_bridge = CoreBridge(ws_manager)
    asyncio.create_task(core_bridge.start())
    
    yield
    await core_bridge.stop()

app = FastAPI(title="Copy Trading Dashboard", version="1.0.0", lifespan=lifespan)

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000", "http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.include_router(targets.router, prefix="/api/targets", tags=["targets"])
app.include_router(signals.router, prefix="/api/signals", tags=["signals"])
app.include_router(analytics.router, prefix="/api/analytics", tags=["analytics"])
app.include_router(system.router, prefix="/api/system", tags=["system"])

@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    await ws_manager.connect(websocket)
    try:
        while True:
            await websocket.receive_text()
    except WebSocketDisconnect:
        ws_manager.disconnect(websocket)

# Production: serve frontend
# app.mount("/", StaticFiles(directory="frontend/dist", html=True), name="frontend")
```

## 2.4 WebSocket Manager

```python
# backend/services/websocket_manager.py

from fastapi import WebSocket
from typing import List, Dict, Any
from datetime import datetime
import json
import asyncio

class WebSocketManager:
    def __init__(self):
        self.active_connections: List[WebSocket] = []
        self._lock = asyncio.Lock()
    
    async def connect(self, websocket: WebSocket):
        await websocket.accept()
        async with self._lock:
            self.active_connections.append(websocket)
    
    def disconnect(self, websocket: WebSocket):
        if websocket in self.active_connections:
            self.active_connections.remove(websocket)
    
    async def broadcast(self, message_type: str, data: Dict[str, Any]):
        if not self.active_connections:
            return
        
        message = json.dumps({
            "type": message_type,
            "data": data,
            "timestamp": datetime.utcnow().isoformat()
        })
        
        dead = []
        for conn in self.active_connections:
            try:
                await conn.send_text(message)
            except:
                dead.append(conn)
        
        for conn in dead:
            self.disconnect(conn)
    
    async def send_signal(self, signal_dict: dict):
        await self.broadcast("signal", signal_dict)
    
    async def send_position_update(self, position_dict: dict):
        await self.broadcast("position", position_dict)
```

## 2.5 Core Bridge

```python
# backend/services/core_bridge.py

import asyncio
from backend.services.websocket_manager import WebSocketManager
from backend.database.connection import SessionLocal
from backend.database.models import Target, Signal as DBSignal
from core.models import CopyTarget, CopySignal, Platform, TraderStyle
from core.aggregator import SignalAggregator
from core.router import SignalRouter
from core.tracker import PerformanceTracker
from monitors.factory import create_monitors
from adapters.implementations import CallbackAdapter

class CoreBridge:
    """Bridges core service to FastAPI/WebSocket layer."""
    
    def __init__(self, ws_manager: WebSocketManager):
        self.ws_manager = ws_manager
        self.monitors = []
        self.aggregator = None
        self.router = None
        self.tracker = None
        self._running = False
    
    async def start(self):
        self._running = True
        
        # Load targets from DB
        targets = self._load_targets()
        
        config = {
            "hyperliquid_poll_interval": 3.0,
            "solana_poll_interval": 5.0
        }
        
        self.monitors = create_monitors(targets, config)
        self.aggregator = SignalAggregator()
        self.router = SignalRouter()
        self.tracker = PerformanceTracker()
        
        # Wire WebSocket output
        self.router.add_adapter(CallbackAdapter(self._on_signal, "websocket"))
        
        # Wire events
        for monitor in self.monitors:
            monitor.subscribe(self._on_position_change)
        self.aggregator.subscribe(self._on_aggregated_signal)
        
        await self.router.start()
        
        # Start monitors
        tasks = [asyncio.create_task(m.start()) for m in self.monitors]
        await asyncio.gather(*tasks, return_exceptions=True)
    
    async def stop(self):
        self._running = False
        for monitor in self.monitors:
            await monitor.stop()
        await self.router.stop()
    
    def _load_targets(self) -> list[CopyTarget]:
        db = SessionLocal()
        try:
            db_targets = db.query(Target).filter(Target.enabled == True).all()
            return [
                CopyTarget(
                    address=t.address,
                    alias=t.alias,
                    platform=Platform(t.platform),
                    style=TraderStyle(t.style),
                    weight=t.weight,
                    min_position_usd=t.min_position_usd,
                    track_assets=t.track_assets,
                    tags=t.tags,
                    enabled=t.enabled
                )
                for t in db_targets
            ]
        finally:
            db.close()
    
    async def _on_position_change(self, change):
        await self.aggregator.ingest(change)
    
    async def _on_aggregated_signal(self, signal: CopySignal):
        self.tracker.record_signal(signal)
        self._save_signal(signal)
        await self.router.route(signal)
    
    async def _on_signal(self, signal: CopySignal) -> bool:
        await self.ws_manager.send_signal(signal.to_dict())
        return True
    
    def _save_signal(self, signal: CopySignal):
        db = SessionLocal()
        try:
            db_signal = DBSignal(
                signal_id=signal.id,
                asset=signal.asset,
                direction=signal.direction.value,
                strength=signal.strength.name,
                confidence=signal.confidence,
                source_count=signal.source_count,
                primary_source=signal.primary_source,
                sources=signal.sources,
                avg_entry_price=signal.avg_entry_price,
                total_size_usd=signal.total_size_usd,
                avg_leverage=signal.avg_leverage,
                timestamp=signal.timestamp,
                expires_at=signal.expires_at,
                raw_data=signal.raw_changes
            )
            db.add(db_signal)
            db.commit()
        finally:
            db.close()
```

## 2.6 API Routes - Targets

```python
# backend/routers/targets.py

from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session
from pydantic import BaseModel, Field
from typing import Optional, List
from backend.database.connection import get_db
from backend.database.models import Target

router = APIRouter()

class TargetCreate(BaseModel):
    address: str
    alias: str
    platform: str = "hyperliquid"
    style: str = "swing"
    weight: float = Field(default=0.5, ge=0.0, le=1.0)
    min_position_usd: float = Field(default=5000, ge=0)
    track_assets: List[str] = ["*"]
    tags: List[str] = []
    notes: Optional[str] = None

class TargetUpdate(BaseModel):
    alias: Optional[str] = None
    style: Optional[str] = None
    weight: Optional[float] = Field(default=None, ge=0.0, le=1.0)
    min_position_usd: Optional[float] = None
    track_assets: Optional[List[str]] = None
    tags: Optional[List[str]] = None
    notes: Optional[str] = None
    enabled: Optional[bool] = None

@router.get("/")
async def list_targets(enabled_only: bool = False, platform: Optional[str] = None, db: Session = Depends(get_db)):
    query = db.query(Target)
    if enabled_only:
        query = query.filter(Target.enabled == True)
    if platform:
        query = query.filter(Target.platform == platform)
    return query.order_by(Target.win_rate.desc()).all()

@router.get("/{target_id}")
async def get_target(target_id: int, db: Session = Depends(get_db)):
    target = db.query(Target).filter(Target.id == target_id).first()
    if not target:
        raise HTTPException(status_code=404, detail="Target not found")
    return target

@router.post("/")
async def create_target(target: TargetCreate, db: Session = Depends(get_db)):
    existing = db.query(Target).filter(
        (Target.address == target.address) | (Target.alias == target.alias)
    ).first()
    if existing:
        raise HTTPException(status_code=400, detail="Address or alias exists")
    
    db_target = Target(**target.model_dump())
    db.add(db_target)
    db.commit()
    db.refresh(db_target)
    return db_target

@router.patch("/{target_id}")
async def update_target(target_id: int, updates: TargetUpdate, db: Session = Depends(get_db)):
    target = db.query(Target).filter(Target.id == target_id).first()
    if not target:
        raise HTTPException(status_code=404, detail="Target not found")
    
    for field, value in updates.model_dump(exclude_unset=True).items():
        setattr(target, field, value)
    
    db.commit()
    db.refresh(target)
    return target

@router.delete("/{target_id}")
async def delete_target(target_id: int, db: Session = Depends(get_db)):
    target = db.query(Target).filter(Target.id == target_id).first()
    if not target:
        raise HTTPException(status_code=404, detail="Target not found")
    db.delete(target)
    db.commit()
    return {"status": "deleted"}

@router.post("/{target_id}/toggle")
async def toggle_target(target_id: int, db: Session = Depends(get_db)):
    target = db.query(Target).filter(Target.id == target_id).first()
    if not target:
        raise HTTPException(status_code=404, detail="Target not found")
    target.enabled = not target.enabled
    db.commit()
    return {"enabled": target.enabled}
```

## 2.7 API Routes - Signals

```python
# backend/routers/signals.py

from fastapi import APIRouter, Depends, Query
from sqlalchemy.orm import Session
from sqlalchemy import desc
from typing import Optional
from datetime import datetime, timedelta
from backend.database.connection import get_db
from backend.database.models import Signal

router = APIRouter()

@router.get("/")
async def list_signals(
    asset: Optional[str] = None,
    direction: Optional[str] = None,
    strength: Optional[str] = None,
    status: Optional[str] = None,
    since: Optional[datetime] = None,
    limit: int = Query(default=50, le=500),
    offset: int = 0,
    db: Session = Depends(get_db)
):
    query = db.query(Signal)
    if asset:
        query = query.filter(Signal.asset == asset)
    if direction:
        query = query.filter(Signal.direction == direction)
    if strength:
        query = query.filter(Signal.strength == strength)
    if status:
        query = query.filter(Signal.status == status)
    if since:
        query = query.filter(Signal.timestamp >= since)
    
    return query.order_by(desc(Signal.timestamp)).offset(offset).limit(limit).all()

@router.get("/live")
async def get_live_signals(db: Session = Depends(get_db)):
    now = datetime.utcnow()
    return db.query(Signal).filter(
        Signal.status == "open",
        Signal.expires_at > now
    ).order_by(desc(Signal.timestamp)).all()

@router.get("/stats")
async def get_signal_stats(period_days: int = 7, db: Session = Depends(get_db)):
    since = datetime.utcnow() - timedelta(days=period_days)
    signals = db.query(Signal).filter(Signal.timestamp >= since).all()
    
    by_strength = {"WEAK": 0, "MODERATE": 0, "STRONG": 0}
    by_direction = {"long": 0, "short": 0, "close": 0}
    by_outcome = {"win": 0, "loss": 0, "breakeven": 0, "open": 0}
    total_pnl, closed = 0, 0
    
    for s in signals:
        by_strength[s.strength] = by_strength.get(s.strength, 0) + 1
        by_direction[s.direction] = by_direction.get(s.direction, 0) + 1
        by_outcome[s.outcome or "open"] += 1
        if s.pnl_pct is not None:
            total_pnl += s.pnl_pct
            closed += 1
    
    return {
        "total_signals": len(signals),
        "by_strength": by_strength,
        "by_direction": by_direction,
        "by_outcome": by_outcome,
        "avg_pnl_pct": total_pnl / closed if closed else 0,
        "win_rate": by_outcome["win"] / closed if closed else 0
    }
```

## 2.8 API Routes - Analytics

```python
# backend/routers/analytics.py

from fastapi import APIRouter, Depends
from sqlalchemy.orm import Session
from sqlalchemy import func
from datetime import datetime, timedelta
from backend.database.connection import get_db
from backend.database.models import Target, Signal

router = APIRouter()

@router.get("/performance")
async def get_performance(period_days: int = 30, db: Session = Depends(get_db)):
    since = datetime.utcnow() - timedelta(days=period_days)
    signals = db.query(Signal).filter(Signal.timestamp >= since, Signal.status == "closed").all()
    
    if not signals:
        return {"error": "No data"}
    
    wins = sum(1 for s in signals if s.outcome == "win")
    total_pnl = sum(s.pnl_pct or 0 for s in signals)
    
    daily_pnl = {}
    for s in signals:
        day = s.timestamp.strftime("%Y-%m-%d")
        daily_pnl[day] = daily_pnl.get(day, 0) + (s.pnl_pct or 0)
    
    return {
        "total_signals": len(signals),
        "win_rate": wins / len(signals),
        "total_pnl_pct": total_pnl,
        "avg_pnl_pct": total_pnl / len(signals),
        "daily_pnl": [{"date": k, "pnl": v} for k, v in sorted(daily_pnl.items())]
    }

@router.get("/leaderboard")
async def get_leaderboard(limit: int = 10, db: Session = Depends(get_db)):
    targets = db.query(Target).filter(Target.total_trades >= 5).order_by(
        Target.win_rate.desc(), Target.avg_pnl_pct.desc()
    ).limit(limit).all()
    
    return [{
        "alias": t.alias, "platform": t.platform, "total_trades": t.total_trades,
        "win_rate": t.win_rate, "avg_pnl_pct": t.avg_pnl_pct
    } for t in targets]

@router.get("/assets")
async def get_asset_breakdown(period_days: int = 7, db: Session = Depends(get_db)):
    since = datetime.utcnow() - timedelta(days=period_days)
    results = db.query(
        Signal.asset, func.count(Signal.id).label("count"), func.avg(Signal.pnl_pct).label("avg_pnl")
    ).filter(Signal.timestamp >= since).group_by(Signal.asset).all()
    
    return [{"asset": r.asset, "signal_count": r.count, "avg_pnl_pct": r.avg_pnl or 0} for r in results]
```

## 2.9 API Routes - System

```python
# backend/routers/system.py

from fastapi import APIRouter, Depends
from sqlalchemy.orm import Session
from backend.database.connection import get_db
from backend.database.models import SystemStatus, Target
from datetime import datetime

router = APIRouter()

@router.get("/health")
async def get_health(db: Session = Depends(get_db)):
    statuses = db.query(SystemStatus).all()
    return {
        "status": "healthy" if all(s.status == "healthy" for s in statuses) else "degraded",
        "components": [{"name": s.component, "status": s.status, "last_check": s.last_check} for s in statuses],
        "timestamp": datetime.utcnow().isoformat()
    }

@router.get("/stats")
async def get_system_stats(db: Session = Depends(get_db)):
    targets = db.query(Target).all()
    return {
        "targets": {
            "total": len(targets),
            "enabled": sum(1 for t in targets if t.enabled),
            "by_platform": {
                "hyperliquid": sum(1 for t in targets if t.platform == "hyperliquid"),
                "solana_dex": sum(1 for t in targets if t.platform == "solana_dex")
            }
        },
        "version": "1.0.0"
    }
```

## 2.10 Verification Gate - Backend

- [ ] Database creates tables on startup
- [ ] Target CRUD endpoints work
- [ ] Signal endpoints filter correctly
- [ ] Analytics calculations accurate
- [ ] WebSocket broadcasts to clients
- [ ] Core bridge starts monitors

---

# PART 3: REACT FRONTEND

## 3.1 Types

```typescript
// frontend/src/types/index.ts

export interface Target {
  id: number;
  address: string;
  alias: string;
  platform: 'hyperliquid' | 'solana_dex';
  style: 'scalper' | 'swing' | 'position';
  weight: number;
  min_position_usd: number;
  track_assets: string[];
  tags: string[];
  notes: string | null;
  enabled: boolean;
  total_trades: number;
  wins: number;
  losses: number;
  win_rate: number;
  avg_pnl_pct: number;
  total_pnl_pct: number;
  last_active: string | null;
}

export interface Signal {
  id: number;
  signal_id: string;
  asset: string;
  direction: 'long' | 'short' | 'close';
  strength: 'WEAK' | 'MODERATE' | 'STRONG';
  confidence: number;
  source_count: number;
  primary_source: string;
  sources: string[];
  avg_entry_price: number;
  total_size_usd: number;
  avg_leverage: number | null;
  timestamp: string;
  status: 'open' | 'closed' | 'expired';
  exit_price: number | null;
  pnl_pct: number | null;
  outcome: 'win' | 'loss' | 'breakeven' | null;
}

export interface WSMessage {
  type: 'signal' | 'position' | 'health';
  data: any;
  timestamp: string;
}
```

## 3.2 Zustand Stores

```typescript
// frontend/src/stores/signalStore.ts

import { create } from 'zustand';
import type { Signal } from '../types';

interface SignalState {
  signals: Signal[];
  liveSignals: Signal[];
  setSignals: (signals: Signal[]) => void;
  addSignal: (signal: Signal) => void;
}

export const useSignalStore = create<SignalState>((set) => ({
  signals: [],
  liveSignals: [],
  setSignals: (signals) => set({ signals }),
  addSignal: (signal) => set((state) => ({
    signals: [signal, ...state.signals].slice(0, 500),
    liveSignals: signal.status === 'open' 
      ? [signal, ...state.liveSignals.filter(s => s.signal_id !== signal.signal_id)]
      : state.liveSignals
  }))
}));


// frontend/src/stores/targetStore.ts

import { create } from 'zustand';
import type { Target } from '../types';

interface TargetState {
  targets: Target[];
  setTargets: (targets: Target[]) => void;
  addTarget: (target: Target) => void;
  updateTarget: (id: number, updates: Partial<Target>) => void;
  removeTarget: (id: number) => void;
}

export const useTargetStore = create<TargetState>((set) => ({
  targets: [],
  setTargets: (targets) => set({ targets }),
  addTarget: (target) => set((state) => ({ targets: [...state.targets, target] })),
  updateTarget: (id, updates) => set((state) => ({
    targets: state.targets.map(t => t.id === id ? { ...t, ...updates } : t)
  })),
  removeTarget: (id) => set((state) => ({ targets: state.targets.filter(t => t.id !== id) }))
}));
```

## 3.3 WebSocket Hook

```typescript
// frontend/src/hooks/useWebSocket.ts

import { useEffect, useRef, useCallback } from 'react';
import { useSignalStore } from '../stores/signalStore';
import type { WSMessage } from '../types';

const WS_URL = import.meta.env.VITE_WS_URL || 'ws://localhost:8000/ws';

export function useWebSocket() {
  const ws = useRef<WebSocket | null>(null);
  const { addSignal } = useSignalStore();
  
  const connect = useCallback(() => {
    if (ws.current?.readyState === WebSocket.OPEN) return;
    
    ws.current = new WebSocket(WS_URL);
    
    ws.current.onmessage = (event) => {
      const message: WSMessage = JSON.parse(event.data);
      if (message.type === 'signal') {
        addSignal(message.data);
        
        if (Notification.permission === 'granted') {
          const icon = message.data.direction === 'long' ? '🟢' : '🔴';
          new Notification(`${icon} ${message.data.asset} ${message.data.direction.toUpperCase()}`, {
            body: `Strength: ${message.data.strength}`,
            tag: message.data.signal_id
          });
        }
      }
    };
    
    ws.current.onclose = () => setTimeout(connect, 3000);
  }, [addSignal]);
  
  useEffect(() => {
    connect();
    return () => ws.current?.close();
  }, [connect]);
}
```

## 3.4 API Client

```typescript
// frontend/src/api/client.ts

const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:8000/api';

async function request<T>(path: string, options?: RequestInit): Promise<T> {
  const res = await fetch(`${API_URL}${path}`, {
    ...options,
    headers: { 'Content-Type': 'application/json', ...options?.headers }
  });
  if (!res.ok) throw new Error(await res.text());
  return res.json();
}

export const api = {
  targets: {
    list: () => request<Target[]>('/targets/'),
    create: (data: any) => request<Target>('/targets/', { method: 'POST', body: JSON.stringify(data) }),
    update: (id: number, data: any) => request<Target>(`/targets/${id}`, { method: 'PATCH', body: JSON.stringify(data) }),
    delete: (id: number) => request(`/targets/${id}`, { method: 'DELETE' }),
    toggle: (id: number) => request<{ enabled: boolean }>(`/targets/${id}/toggle`, { method: 'POST' })
  },
  signals: {
    list: (params?: any) => request<Signal[]>(`/signals/?${new URLSearchParams(params)}`),
    live: () => request<Signal[]>('/signals/live'),
    stats: (days = 7) => request(`/signals/stats?period_days=${days}`)
  },
  analytics: {
    performance: (days = 30) => request(`/analytics/performance?period_days=${days}`),
    leaderboard: (limit = 10) => request(`/analytics/leaderboard?limit=${limit}`),
    assets: (days = 7) => request(`/analytics/assets?period_days=${days}`)
  },
  system: {
    health: () => request('/system/health'),
    stats: () => request('/system/stats')
  }
};
```

## 3.5 Signal Card Component

```tsx
// frontend/src/components/signals/SignalCard.tsx

import { formatDistanceToNow } from 'date-fns';
import type { Signal } from '../../types';

interface Props {
  signal: Signal;
  compact?: boolean;
}

export function SignalCard({ signal, compact = false }: Props) {
  const colors = {
    long: 'bg-green-500/20 text-green-400 border-green-500/30',
    short: 'bg-red-500/20 text-red-400 border-red-500/30',
    close: 'bg-gray-500/20 text-gray-400 border-gray-500/30'
  };
  
  const strengthColors = {
    WEAK: 'bg-yellow-500/20 text-yellow-400',
    MODERATE: 'bg-orange-500/20 text-orange-400',
    STRONG: 'bg-purple-500/20 text-purple-400'
  };
  
  if (compact) {
    return (
      <div className={`p-3 rounded-lg border ${colors[signal.direction]} flex justify-between`}>
        <div className="flex items-center gap-3">
          <span className="font-mono font-bold">{signal.asset}</span>
          <span className={`px-2 py-0.5 rounded text-xs ${strengthColors[signal.strength]}`}>
            {signal.strength}
          </span>
        </div>
        <span className="text-sm text-gray-400">
          {formatDistanceToNow(new Date(signal.timestamp), { addSuffix: true })}
        </span>
      </div>
    );
  }
  
  return (
    <div className={`p-4 rounded-xl border ${colors[signal.direction]} bg-gray-900/50`}>
      <div className="flex justify-between mb-3">
        <div className="flex items-center gap-3">
          <span className="text-2xl font-mono font-bold">{signal.asset}</span>
          <span className={`px-3 py-1 rounded-full text-sm uppercase ${colors[signal.direction]}`}>
            {signal.direction}
          </span>
        </div>
        <span className={`px-2 py-1 rounded text-sm ${strengthColors[signal.strength]}`}>
          {signal.strength}
        </span>
      </div>
      
      <div className="grid grid-cols-4 gap-4 mb-3 text-sm">
        <div>
          <div className="text-gray-500">Entry</div>
          <div className="font-mono">${signal.avg_entry_price.toLocaleString()}</div>
        </div>
        <div>
          <div className="text-gray-500">Size</div>
          <div className="font-mono">${signal.total_size_usd.toLocaleString()}</div>
        </div>
        <div>
          <div className="text-gray-500">Confidence</div>
          <div className="font-mono">{(signal.confidence * 100).toFixed(0)}%</div>
        </div>
        <div>
          <div className="text-gray-500">Leverage</div>
          <div className="font-mono">{signal.avg_leverage?.toFixed(1) || '-'}x</div>
        </div>
      </div>
      
      <div className="flex gap-1 text-sm">
        <span className="text-gray-500">Sources:</span>
        {signal.sources.map((s, i) => (
          <span key={i} className="px-2 py-0.5 bg-gray-800 rounded">{s}</span>
        ))}
      </div>
      
      {signal.pnl_pct !== null && (
        <div className={`mt-3 p-2 rounded text-center font-mono ${signal.pnl_pct >= 0 ? 'bg-green-500/20 text-green-400' : 'bg-red-500/20 text-red-400'}`}>
          {signal.pnl_pct >= 0 ? '+' : ''}{signal.pnl_pct.toFixed(2)}%
        </div>
      )}
    </div>
  );
}
```

## 3.6 Add Target Modal

```tsx
// frontend/src/components/targets/AddTargetModal.tsx

import { useState } from 'react';
import { useTargetStore } from '../../stores/targetStore';
import { api } from '../../api/client';

interface Props {
  isOpen: boolean;
  onClose: () => void;
}

export function AddTargetModal({ isOpen, onClose }: Props) {
  const { addTarget } = useTargetStore();
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  
  const [form, setForm] = useState({
    address: '', alias: '', platform: 'hyperliquid', style: 'swing',
    weight: 0.5, min_position_usd: 5000, track_assets: '*', tags: '', notes: ''
  });
  
  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    setError(null);
    
    try {
      const target = await api.targets.create({
        ...form,
        track_assets: form.track_assets === '*' ? ['*'] : form.track_assets.split(',').map(s => s.trim()),
        tags: form.tags ? form.tags.split(',').map(s => s.trim()) : []
      });
      addTarget(target);
      onClose();
    } catch (err: any) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };
  
  if (!isOpen) return null;
  
  return (
    <div className="fixed inset-0 bg-black/50 flex items-center justify-center z-50">
      <div className="bg-gray-900 rounded-xl p-6 w-full max-w-md border border-gray-800">
        <h2 className="text-xl font-bold mb-4">Add Copy Target</h2>
        
        {error && <div className="p-3 bg-red-500/20 rounded mb-4 text-red-400">{error}</div>}
        
        <form onSubmit={handleSubmit} className="space-y-4">
          <input
            type="text" placeholder="Wallet Address (0x...)"
            value={form.address} onChange={e => setForm({ ...form, address: e.target.value })}
            className="w-full p-3 bg-gray-800 border border-gray-700 rounded-lg font-mono"
            required
          />
          
          <input
            type="text" placeholder="Alias"
            value={form.alias} onChange={e => setForm({ ...form, alias: e.target.value })}
            className="w-full p-3 bg-gray-800 border border-gray-700 rounded-lg"
            required
          />
          
          <div className="grid grid-cols-2 gap-4">
            <select value={form.platform} onChange={e => setForm({ ...form, platform: e.target.value })}
              className="p-3 bg-gray-800 border border-gray-700 rounded-lg">
              <option value="hyperliquid">Hyperliquid</option>
              <option value="solana_dex">Solana DEX</option>
            </select>
            
            <select value={form.style} onChange={e => setForm({ ...form, style: e.target.value })}
              className="p-3 bg-gray-800 border border-gray-700 rounded-lg">
              <option value="scalper">Scalper</option>
              <option value="swing">Swing</option>
              <option value="position">Position</option>
            </select>
          </div>
          
          <div className="grid grid-cols-2 gap-4">
            <input type="number" min="0" max="1" step="0.1" placeholder="Weight"
              value={form.weight} onChange={e => setForm({ ...form, weight: +e.target.value })}
              className="p-3 bg-gray-800 border border-gray-700 rounded-lg"
            />
            <input type="number" min="0" step="1000" placeholder="Min Position $"
              value={form.min_position_usd} onChange={e => setForm({ ...form, min_position_usd: +e.target.value })}
              className="p-3 bg-gray-800 border border-gray-700 rounded-lg"
            />
          </div>
          
          <input type="text" placeholder="Track Assets (* or BTC,ETH)"
            value={form.track_assets} onChange={e => setForm({ ...form, track_assets: e.target.value })}
            className="w-full p-3 bg-gray-800 border border-gray-700 rounded-lg"
          />
          
          <div className="flex gap-3">
            <button type="button" onClick={onClose}
              className="flex-1 p-3 bg-gray-800 rounded-lg hover:bg-gray-700">
              Cancel
            </button>
            <button type="submit" disabled={loading}
              className="flex-1 p-3 bg-blue-600 rounded-lg hover:bg-blue-500 disabled:opacity-50">
              {loading ? 'Adding...' : 'Add Target'}
            </button>
          </div>
        </form>
      </div>
    </div>
  );
}
```

## 3.7 Dashboard Page

```tsx
// frontend/src/pages/Dashboard.tsx

import { useEffect, useState } from 'react';
import { useSignalStore } from '../stores/signalStore';
import { useTargetStore } from '../stores/targetStore';
import { api } from '../api/client';
import { SignalCard } from '../components/signals/SignalCard';

export function Dashboard() {
  const { signals, liveSignals, setSignals } = useSignalStore();
  const { targets, setTargets } = useTargetStore();
  
  useEffect(() => {
    api.signals.list({ limit: 50 }).then(setSignals);
    api.targets.list().then(setTargets);
  }, []);
  
  const stats = {
    activeTargets: targets.filter(t => t.enabled).length,
    liveSignals: liveSignals.length,
    todaySignals: signals.filter(s => 
      new Date(s.timestamp).toDateString() === new Date().toDateString()
    ).length,
    avgWinRate: targets.length 
      ? targets.reduce((s, t) => s + t.win_rate, 0) / targets.length 
      : 0
  };
  
  return (
    <div className="space-y-6">
      <div className="grid grid-cols-4 gap-4">
        {[
          ['Active Targets', stats.activeTargets],
          ['Live Signals', stats.liveSignals, 'text-green-400'],
          ["Today's Signals", stats.todaySignals],
          ['Avg Win Rate', `${(stats.avgWinRate * 100).toFixed(1)}%`]
        ].map(([label, value, color]) => (
          <div key={label as string} className="p-4 bg-gray-900 rounded-xl border border-gray-800">
            <div className="text-sm text-gray-500 uppercase">{label}</div>
            <div className={`text-3xl font-bold ${color || ''}`}>{value}</div>
          </div>
        ))}
      </div>
      
      <div className="grid grid-cols-3 gap-6">
        <div className="col-span-2 space-y-4">
          <h2 className="text-xl font-semibold">Live Signals</h2>
          {liveSignals.length === 0 ? (
            <div className="p-8 text-center text-gray-500 bg-gray-900 rounded-xl">
              No active signals
            </div>
          ) : (
            liveSignals.slice(0, 5).map(s => <SignalCard key={s.signal_id} signal={s} />)
          )}
          
          <h2 className="text-xl font-semibold mt-8">Recent Activity</h2>
          {signals.slice(0, 10).map(s => <SignalCard key={s.signal_id} signal={s} compact />)}
        </div>
        
        <div className="space-y-6">
          <div className="p-4 bg-gray-900 rounded-xl border border-gray-800">
            <h3 className="font-semibold mb-4">Top Performers</h3>
            {targets.filter(t => t.total_trades >= 5)
              .sort((a, b) => b.win_rate - a.win_rate)
              .slice(0, 5)
              .map(t => (
                <div key={t.id} className="flex justify-between py-2 border-b border-gray-800 last:border-0">
                  <span>{t.alias}</span>
                  <span className="text-green-400">{(t.win_rate * 100).toFixed(0)}%</span>
                </div>
              ))}
          </div>
        </div>
      </div>
    </div>
  );
}
```

## 3.8 Targets Page

```tsx
// frontend/src/pages/Targets.tsx

import { useEffect, useState } from 'react';
import { useTargetStore } from '../stores/targetStore';
import { api } from '../api/client';
import { AddTargetModal } from '../components/targets/AddTargetModal';

export function Targets() {
  const { targets, setTargets, updateTarget, removeTarget } = useTargetStore();
  const [showAdd, setShowAdd] = useState(false);
  const [filter, setFilter] = useState<'all' | 'enabled' | 'disabled'>('all');
  
  useEffect(() => {
    api.targets.list().then(setTargets);
  }, []);
  
  const filtered = targets.filter(t => 
    filter === 'all' ? true : filter === 'enabled' ? t.enabled : !t.enabled
  );
  
  const handleToggle = async (id: number) => {
    const { enabled } = await api.targets.toggle(id);
    updateTarget(id, { enabled });
  };
  
  const handleDelete = async (id: number) => {
    if (confirm('Delete this target?')) {
      await api.targets.delete(id);
      removeTarget(id);
    }
  };
  
  return (
    <div className="space-y-6">
      <div className="flex justify-between items-center">
        <div>
          <h1 className="text-2xl font-bold">Copy Targets</h1>
          <p className="text-gray-500">Manage wallets to monitor</p>
        </div>
        <button onClick={() => setShowAdd(true)}
          className="px-4 py-2 bg-blue-600 rounded-lg hover:bg-blue-500">
          + Add Wallet
        </button>
      </div>
      
      <div className="flex gap-2">
        {(['all', 'enabled', 'disabled'] as const).map(f => (
          <button key={f} onClick={() => setFilter(f)}
            className={`px-4 py-2 rounded-lg capitalize ${filter === f ? 'bg-blue-500/20 text-blue-400' : 'bg-gray-800'}`}>
            {f}
          </button>
        ))}
      </div>
      
      <div className="grid grid-cols-3 gap-4">
        {filtered.map(t => (
          <div key={t.id} className={`p-4 rounded-xl border ${t.enabled ? 'border-gray-700' : 'border-gray-800 opacity-50'} bg-gray-900`}>
            <div className="flex justify-between mb-2">
              <span className="font-bold">{t.alias}</span>
              <span className="text-sm text-gray-500">{t.platform}</span>
            </div>
            <div className="font-mono text-xs text-gray-500 truncate mb-3">{t.address}</div>
            
            <div className="grid grid-cols-3 gap-2 text-sm mb-3">
              <div>
                <div className="text-gray-500">Trades</div>
                <div>{t.total_trades}</div>
              </div>
              <div>
                <div className="text-gray-500">Win Rate</div>
                <div className="text-green-400">{(t.win_rate * 100).toFixed(0)}%</div>
              </div>
              <div>
                <div className="text-gray-500">Avg PnL</div>
                <div className={t.avg_pnl_pct >= 0 ? 'text-green-400' : 'text-red-400'}>
                  {t.avg_pnl_pct.toFixed(1)}%
                </div>
              </div>
            </div>
            
            <div className="flex gap-2">
              <button onClick={() => handleToggle(t.id)}
                className={`flex-1 py-2 rounded ${t.enabled ? 'bg-yellow-500/20 text-yellow-400' : 'bg-green-500/20 text-green-400'}`}>
                {t.enabled ? 'Disable' : 'Enable'}
              </button>
              <button onClick={() => handleDelete(t.id)}
                className="px-4 py-2 bg-red-500/20 text-red-400 rounded">
                Delete
              </button>
            </div>
          </div>
        ))}
      </div>
      
      <AddTargetModal isOpen={showAdd} onClose={() => setShowAdd(false)} />
    </div>
  );
}
```

## 3.9 App Entry

```tsx
// frontend/src/App.tsx

import { BrowserRouter, Routes, Route, NavLink } from 'react-router-dom';
import { Dashboard } from './pages/Dashboard';
import { Targets } from './pages/Targets';
import { useWebSocket } from './hooks/useWebSocket';

function App() {
  useWebSocket();
  
  return (
    <BrowserRouter>
      <div className="min-h-screen bg-gray-950 text-white flex">
        <aside className="w-64 bg-gray-900 border-r border-gray-800 p-4">
          <div className="text-xl font-bold mb-8 bg-gradient-to-r from-blue-400 to-purple-500 bg-clip-text text-transparent">
            CopyTrader
          </div>
          <nav className="space-y-2">
            {[['/', 'Dashboard'], ['/targets', 'Targets']].map(([to, label]) => (
              <NavLink key={to} to={to}
                className={({ isActive }) => `block p-3 rounded-lg ${isActive ? 'bg-gray-800' : 'hover:bg-gray-800/50'}`}>
                {label}
              </NavLink>
            ))}
          </nav>
        </aside>
        
        <main className="flex-1 p-6">
          <Routes>
            <Route path="/" element={<Dashboard />} />
            <Route path="/targets" element={<Targets />} />
          </Routes>
        </main>
      </div>
    </BrowserRouter>
  );
}

export default App;
```

## 3.10 Verification Gate - Frontend

- [ ] Dashboard loads data on mount
- [ ] WebSocket receives live signals
- [ ] Add Target modal creates target
- [ ] Toggle/delete work
- [ ] Responsive layout
- [ ] Notifications fire

---

# PART 4: DEPLOYMENT

## 4.1 Docker Setup

```dockerfile
# Dockerfile

FROM python:3.11-slim as backend
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY core/ ./core/
COPY monitors/ ./monitors/
COPY adapters/ ./adapters/
COPY backend/ ./backend/

FROM node:20-slim as frontend-build
WORKDIR /app
COPY frontend/package*.json ./
RUN npm ci
COPY frontend/ .
RUN npm run build

FROM python:3.11-slim
WORKDIR /app
COPY --from=backend /app /app
COPY --from=backend /usr/local/lib/python3.11/site-packages /usr/local/lib/python3.11/site-packages
COPY --from=frontend-build /app/dist /app/frontend/dist
RUN pip install uvicorn
EXPOSE 8000
CMD ["uvicorn", "backend.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```yaml
# docker-compose.yml

version: '3.8'
services:
  app:
    build: .
    ports:
      - "8000:8000"
    volumes:
      - ./data:/app/data
      - ./config.yaml:/app/config.yaml:ro
    environment:
      - DATABASE_URL=sqlite:///./data/copy_trading.db
    restart: unless-stopped
```

## 4.2 Configuration

```yaml
# config.yaml

aggregation_window: 60
signal_ttl: 300
hyperliquid_poll_interval: 3.0
solana_poll_interval: 5.0
tracker_path: "data/performance.json"

outputs:
  console_verbose: false
  file_path: "data/signals.jsonl"
  webhook_url: null
  telegram_token: null
  telegram_chat: null
```

## 4.3 Requirements

```
# requirements.txt

fastapi>=0.109.0
uvicorn>=0.27.0
sqlalchemy>=2.0.0
aiohttp>=3.9.0
pydantic>=2.0.0
python-multipart>=0.0.6
websockets>=12.0
pyyaml>=6.0
```

```json
// frontend/package.json (dependencies)

{
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.22.0",
    "zustand": "^4.5.0",
    "date-fns": "^3.3.0"
  },
  "devDependencies": {
    "@types/react": "^18.2.0",
    "@vitejs/plugin-react": "^4.2.0",
    "autoprefixer": "^10.4.0",
    "postcss": "^8.4.0",
    "tailwindcss": "^3.4.0",
    "typescript": "^5.3.0",
    "vite": "^5.1.0"
  }
}
```

## 4.4 Final Checklist

### Core Service
- [ ] Models serialize correctly
- [ ] Hyperliquid monitor fetches positions
- [ ] Aggregator generates correct signals
- [ ] Router forwards to adapters
- [ ] Tracker persists stats

### Backend
- [ ] Database tables created
- [ ] All endpoints functional
- [ ] WebSocket broadcasts work
- [ ] Core bridge starts monitors

### Frontend
- [ ] Dashboard renders
- [ ] Real-time updates via WebSocket
- [ ] Target CRUD works
- [ ] Mobile responsive

### Deployment
- [ ] Docker builds successfully
- [ ] Container starts without errors
- [ ] Frontend served correctly
- [ ] Data persists across restarts
