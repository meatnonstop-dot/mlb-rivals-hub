#!/usr/bin/env python3
"""
MLB Rivals Hub — Asset Downloader
Run this script once to download the official event images from the MLB Rivals CDN.
Requires: Python 3.6+ (no extra packages needed)

Usage:
  python download_assets.py
"""

import urllib.request
import os
import sys

ASSETS = [
    # (url, local_path)
    (
        "https://hive-fn.qpyou.cn/webdev/hive_community/MLB9IRIVALS/image/2026/02/27/20260227_135508_jz9Ml6iljx.jpg",
        "assets/images/ui/featured-wbc.svg"    # rename to .jpg after download
    ),
    (
        "https://hive-fn.qpyou.cn/webdev/hive_community/MLB9IRIVALS/image/2026/02/26/20260226_105752_xzWm02ZrYQ.jpeg",
        "assets/images/ui/event-30trade.svg"
    ),
    (
        "https://hive-fn.qpyou.cn/webdev/hive_community/MLB9IRIVALS/image/2026/02/25/20260225_120847_GejDKfN18z.jpg",
        "assets/images/ui/event-wbc-match.svg"
    ),
    (
        "https://hive-fn.qpyou.cn/webdev/hive_community/MLB9IRIVALS/image/2026/02/25/20260225_103619_54wm6WBET1.jpg",
        "assets/images/ui/event-wbc-promo.svg"
    ),
    (
        "https://hive-fn.qpyou.cn/webdev/hive_community/MLB9IRIVALS/image/2026/02/11/20260211_152932_LW0OSkRCGO.jpeg",
        "assets/images/ui/event-spring.svg"
    ),
    (
        "https://hive-fn.qpyou.cn/webdev/hive_community/MLB9IRIVALS/image/2026/02/12/20260212_172034_rhX03xE71u.jpeg",
        "assets/images/ui/event-spring2.svg"
    ),
    (
        "https://hive-fn.qpyou.cn/webdev/hive_community/MLB9IRIVALS/image/2026/02/25/20260225_192032_zaL19Y6P2x.jpeg",
        "assets/images/ui/event-rbi.svg"
    ),
    (
        "https://hive-fn.qpyou.cn/webdev/hive_community/MLB9IRIVALS/image/2026/02/09/20260209_155651_1Yoqh2u89S.png",
        "assets/images/ui/event-showdown.svg"
    ),
    (
        "https://hive-fn.qpyou.cn/webdev/hive_community/MLB9IRIVALS/image/2026/02/04/20260204_192102_Ndc05AGkQ5.jpg",
        "assets/images/ui/event-tiebreaker.svg"
    ),
]

# After download, update index.html to use real extensions
REPLACEMENTS = [
    ("assets/images/ui/featured-wbc.svg",    "assets/images/ui/featured-wbc.jpg"),
    ("assets/images/ui/event-30trade.svg",   "assets/images/ui/event-30trade.jpeg"),
    ("assets/images/ui/event-wbc-match.svg", "assets/images/ui/event-wbc-match.jpg"),
    ("assets/images/ui/event-wbc-promo.svg", "assets/images/ui/event-wbc-promo.jpg"),
    ("assets/images/ui/event-spring.svg",    "assets/images/ui/event-spring.jpeg"),
    ("assets/images/ui/event-spring2.svg",   "assets/images/ui/event-spring2.jpeg"),
    ("assets/images/ui/event-rbi.svg",       "assets/images/ui/event-rbi.jpeg"),
    ("assets/images/ui/event-showdown.svg",  "assets/images/ui/event-showdown.png"),
    ("assets/images/ui/event-tiebreaker.svg","assets/images/ui/event-tiebreaker.jpg"),
]

def download(url, svg_placeholder):
    # Derive the real filename from the replacement map
    real_path = next((r for old, r in REPLACEMENTS if old == svg_placeholder), svg_placeholder)
    headers = {"User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"}
    try:
        req = urllib.request.Request(url, headers=headers)
        with urllib.request.urlopen(req, timeout=15) as resp:
            data = resp.read()
        with open(real_path, 'wb') as f:
            f.write(data)
        print(f"  ✓  {real_path}")
        return True
    except Exception as e:
        print(f"  ✗  {real_path} — {e}")
        return False

def patch_html():
    with open("index.html", "r") as f:
        html = f.read()
    for old, new in REPLACEMENTS:
        html = html.replace(old, new)
    with open("index.html", "w") as f:
        f.write(html)
    print("\n✓ index.html updated to use downloaded images.")

if __name__ == "__main__":
    print("MLB Rivals Hub — Downloading event images...\n")
    ok = sum(download(url, path) for url, path in ASSETS)
    print(f"\n{ok}/{len(ASSETS)} images downloaded.")
    if ok > 0:
        patch_html()
    print("\nDone. Run a local server and check your site:")
    print("  python -m http.server 8000")
