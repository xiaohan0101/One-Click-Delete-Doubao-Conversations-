// ==UserScript==
// @name         豆包批量删除对话 稳定版
// @namespace    https://www.doubao.com/
// @version      11.0.0
// @description  稳定加载并批量删除豆包历史对话
// @author       Codex
// @match        https://www.doubao.com/*
// @grant        none
// @run-at       document-start
// ==/UserScript==

(function () {
  'use strict';

  try {
    if (window.top !== window.self) return;
  } catch (_) {
    return;
  }

  const VERSION = '11.0.0';
  const LOG_PREFIX = `[豆包批删 v${VERSION}]`;
  const API_ORIGIN = 'https://www.doubao.com';
  const PAGE_SIZE = 50;
  const DELETE_CHUNK_SIZE = 5;
  const REQUEST_TIMEOUT = 20000;
  const PAGE_DELAY = 180;
  const DELETE_DELAY = 450;
  const MAX_PAGES = 500;

  let capturedSearch = '';
  let activeController = null;

  const state = {
    mounted: false,
    busy: false,
    stopped: false,
    page: 0,
    hasMore: true,
    loadedAll: false,
    nextConvVersion: '0',
    items: [],
    itemMap: new Map(),
    selected: new Set(),
    deleted: 0,
    failed: 0,
    status: '待加载',
    detail: '',
  };

  const el = {};

  function log(...args) {
    console.log(LOG_PREFIX, ...args);
  }

  function warn(...args) {
    console.warn(LOG_PREFIX, ...args);
  }

  function sleep(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
  }

  function uuid() {
    if (crypto && typeof crypto.randomUUID === 'function') return crypto.randomUUID();
    return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, ch => {
      const r = Math.random() * 16 | 0;
      const v = ch === 'x' ? r : (r & 0x3 | 0x8);
      return v.toString(16);
    });
  }

  function scoreSearch(search) {
    try {
      const params = new URLSearchParams(search);
      let score = 0;
      if (params.get('version_code')) score += 1;
      if (params.get('aid')) score += 1;
      if (params.get('device_id')) score += 3;
      if (params.get('web_id')) score += 3;
      if (params.get('tea_uuid')) score += 2;
      if (params.get('web_tab_id')) score += 1;
      return score;
    } catch (_) {
      return 0;
    }
  }

  function captureUrl(input) {
    try {
      const rawUrl = typeof input === 'string' ? input : (input && input.url) || '';
      if (!rawUrl || !rawUrl.includes('/im/')) return;
      const url = new URL(rawUrl, location.href);
      if (url.hostname !== 'www.doubao.com') return;
      if (!capturedSearch || scoreSearch(url.search) > scoreSearch(capturedSearch)) {
        capturedSearch = url.search;
        log('已同步接口参数', capturedSearch.slice(0, 120));
      }
    } catch (_) {}
