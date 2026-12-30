---
title: "암호 테스트"
mdchirp_id: "new-1798618644792"
mdchirp_secret: true
date: 2026-12-30 17:19:08 +0900
description: "비밀글입니다."
toc: true
comments: true
render_with_liquid: false
---

<div id="mdchirp-secret">
<p><i class="fas fa-lock fa-fw"></i> 암호를 입력하면 볼 수 있습니다.</p>
<form class="d-flex" style="gap:.5rem;max-width:26rem">
<input type="password" class="form-control" aria-label="암호" placeholder="암호" autocomplete="off" required style="flex:1;min-width:0;padding:.4rem .75rem;border:1px solid var(--btn-border-color);border-radius:.5rem;background:var(--card-bg);color:var(--text-color)">
<button type="submit" class="btn" style="white-space:nowrap;border:1px solid var(--btn-border-color);color:var(--link-color)">확인</button>
</form>
<p role="status" class="small mt-2" style="min-height:1.5em"></p>
<noscript>비밀글을 열려면 자바스크립트가 필요합니다.</noscript>
</div>
<script type="application/json" id="mdchirp-secret-data">{"v":1,"toc":"","iterations":600000,"salt":"nbFZqEZraAmfDgtHaKB68Q==","iv":"elvS0YFdmtx2AOjM","body":"xaXHCSK5FxqnSPJQ9hNTcUMLs3CW/vJWFSDR0kGdmpN1qUGF6n19Q8z1ivjz6TdIvF3nm0mq7QabTfRhR7CBsnQloQVH1HjRYiMaIhSVCCkHVRjtZBnD3iV+FE0CJFAFLo9EEx15iRqkCSMKuq4FT5YRWkBOE6xCHMJ2cM3dAZFTpSgCtXfc+f7Z8mz9sGd0ae02E1dQnFFmUKrhNcO9OSq3WV2D943cAVykbA4WGeYiFruS2+0WvhNjD0VuNREaW+Vgor6aycayr6mxiLvq3uxQR6d54Zi8B5nemNT0SL5JjwAie4YxIxWcdUF+fs4XI11g28ifkwmW40O1Ay/azH0KEuU6rEz/xkQIsIe34YR8mDXSfGM92vijZ+DufY5U23SPGOncFt5eJWhiE2sX8P8ZqxSw8lxtx50HKuqGflmAi+3i9FuCfmfcduiNSvyOQzD1ObUW2uSnTtls1YfTvZ0FHfcWRT1TguVX1aInTpnA/1vm/EHtqtpUUOEQKXBaTv0a0MSeY8wqSe4W+7gp1Ao9aZJnqsZktxulDre6m0WHb0Zn1CLK1NRHv3N7hWiyZnn+HOiMb2kwaEMiH8T1QFxzllKm0+XuFCjGCvE8it9On+YpTpN+6DvxhZEHr9duSMXMX4F00VzW98qVt8l2jAFQSyRPyQfoxHkEjSBpbzvXXbMh3GlZHX6FIZsd6TbrGr5hubJEvxoenH9R2ONDZ9eMJrI80a56D+c8RhgrCQI7xAuSP87W/7z1rtyTTrkNR2B/ecMxokQjoV1JB4axK1SSLX9NTuFTh4767XnHDqAP4pfrPA4B2lyKAuNoDw/4f++ocWpmjC4qgkWn50apIHT/4byd0sRxn+///lA6Z19y7m4Z22r3C2KyrQ2RtsNCxbQnX9cZj8FBjxUjai6VViAGVRaoI5e4C1IRit4kZfaPNB3rYOSpiulgo9GH/AJAeo8bTWWvpg=="}</script>
<script>
/* global document, window, sessionStorage, location, crypto, atob, fetch, TextEncoder, TextDecoder, Blob, URL */
/* 비밀글 페이지에 그대로 끼워 넣는다. 테마가 줄바꿈을 모두 없애므로 블록 주석만 쓰고 문장은 ; 로 끝낸다. */
/* prettier-ignore */
;(function () {
  var box = document.getElementById('mdchirp-secret');
  var data = JSON.parse(document.getElementById('mdchirp-secret-data').textContent);
  var slot = 'mdchirp-secret:' + data.salt;
  var article = box.closest('article');
  var saved = null;
  try { saved = JSON.parse(sessionStorage.getItem(slot)); } catch { saved = null; }

  function bytes(text) {
    return Uint8Array.from(atob(text), function (c) { return c.charCodeAt(0); });
  }

  if (saved) { show(saved); } else { lock(); }

  function lock() {
    var style = document.createElement('style');
    style.textContent = '#toc-bar,#toc-solo-trigger,.readtime{display:none!important}';
    document.head.appendChild(style);
    if (article) { article.dataset.toc = 'false'; }
    var form = box.querySelector('form');
    var input = form.querySelector('input');
    var button = form.querySelector('button');
    var note = box.querySelector('[role="status"]');
    var busy = false;
    form.addEventListener('submit', function (event) {
      event.preventDefault();
      if (busy) { return; }
      if (!window.crypto || !crypto.subtle) { note.textContent = '이 브라우저에서는 비밀글을 열 수 없습니다.'; return; }
      busy = true;
      button.disabled = true;
      note.textContent = '확인하는 중…';
      open(input.value).then(function (text) {
        sessionStorage.setItem(slot, text);
        /* 테마 스크립트는 불러올 때 한 번만 초기화되므로, 새로 고쳐 본문을 파싱 중에 써 넣는다. */
        location.reload();
      }).catch(function (error) {
        busy = false;
        button.disabled = false;
        note.textContent = error && error.name === 'OperationError' ? '암호가 맞지 않습니다.' : '글을 열지 못했습니다. 다시 시도해 주세요.';
        input.select();
      });
    });
  }

  function open(password) {
    return crypto.subtle.importKey('raw', new TextEncoder().encode(password.normalize('NFC').trim()), 'PBKDF2', false, ['deriveKey'])
      .then(function (base) {
        return crypto.subtle.deriveKey({ name: 'PBKDF2', hash: 'SHA-256', salt: bytes(data.salt), iterations: data.iterations }, base, { name: 'AES-GCM', length: 256 }, false, ['decrypt']);
      })
      .then(function (key) { return crypto.subtle.decrypt({ name: 'AES-GCM', iv: bytes(data.iv) }, key, bytes(data.body)); })
      .then(function (plain) { return new TextDecoder().decode(plain); });
  }

  function show(post) {
    box.remove();
    var desc = article && article.querySelector('.post-desc');
    if (desc) { if (post.description) { desc.textContent = post.description; } else { desc.remove(); } }
    var read = article && article.querySelector('.readtime');
    if (read && post.readTime) { read.outerHTML = post.readTime; }
    var row = article && article.querySelector('.post-meta > .d-flex');
    if (row && post.cover) { row.insertAdjacentHTML('beforebegin', post.cover); }
    if (post.hasMedia) { media(post.key); }
    document.write(post.html);
  }

  function media(rawKey) {
    var real, boxes = [];
    /* GLightbox 는 초기화할 때 링크를 한 번만 읽는다. 감싸 두었다가 이미지를 푼 뒤 다시 읽게 한다. */
    Object.defineProperty(window, 'GLightbox', {
      configurable: true,
      get: function () { return real && function (options) { var it = real(options); boxes.push(it); return it; }; },
      set: function (value) { real = value; }
    });
    document.addEventListener('DOMContentLoaded', function () {
      var urls = {};
      var nodes = Array.from(document.querySelectorAll('[data-mdc-src],[data-mdc-href],[data-mdc-poster]'));
      var key = crypto.subtle.importKey('raw', bytes(rawKey), 'AES-GCM', false, ['decrypt']);
      /* 암호화된 파일은 앞 12바이트가 IV 다. 같은 파일은 한 번만 받아 푼다. */
      function load(from, type) {
        if (!urls[from]) {
          urls[from] = Promise.all([key, fetch(from).then(function (r) { if (!r.ok) { throw new Error(String(r.status)); } return r.arrayBuffer(); })])
            .then(function (got) { return crypto.subtle.decrypt({ name: 'AES-GCM', iv: got[1].slice(0, 12) }, got[0], got[1].slice(12)); })
            .then(function (plain) { return URL.createObjectURL(new Blob([plain], { type: type })); });
        }
        return urls[from];
      }
      var jobs = [];
      nodes.forEach(function (node) {
        ['src', 'href', 'poster'].forEach(function (attr) {
          var from = node.getAttribute('data-mdc-' + attr);
          if (!from) { return; }
          var type = node.getAttribute(attr === 'poster' ? 'data-mdc-poster-type' : 'data-mdc-type');
          jobs.push(load(from, type).then(function (url) {
            if (node.tagName === 'IMG') {
              node.addEventListener('load', function () { node.parentElement.classList.remove('shimmer', 'blur'); });
            }
            node.setAttribute(attr, url);
            if (node.tagName === 'SOURCE') { node.parentElement.load(); }
          }));
        });
      });
      Promise.allSettled(jobs).then(function () { boxes.forEach(function (it) { it.reload(); }); });
    });
  }
})();
</script>
