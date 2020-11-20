```js
  _.__mathquillify = function () {
    super_.__mathquillify.apply(this, arguments);
    this.__controller.editable = true;
    this.__controller.delegateMouseEvents();
    this.__controller.editablesTextareaEvents();
    return this;
  };
  _.focus = function () { this.__controller.textarea.focus(); return this; };
  _.blur = function () { this.__controller.textarea.blur(); return this; };
  _.write = function (latex) {
    this.__controller.writeLatex(latex);
    this.__controller.scrollHoriz();
    if (this.__controller.blurred) this.__controller.cursor.hide().parent.blur();
    return this;
  };
  _.empty = function () {
    const { root } = this.__controller;
    const { cursor } = this.__controller;
    root.eachChild('postOrder', 'dispose');
    root.ends[L] = root.ends[R] = 0;
    root.jQ.empty();
    delete cursor.selection;
    cursor.insAtRightEnd(root);
    return this;
  };
  _.cmd = function (cmd) {
    const ctrlr = this.__controller.notify();
    const { cursor } = ctrlr;
    if (/^\\[a-z]+$/i.test(cmd) && !cursor.isTooDeep()) {
      cmd = cmd.slice(1);
      const klass = LatexCmds[cmd];
      if (klass) {
        cmd = klass(cmd);
        if (cursor.selection) cmd.replaces(cursor.replaceSelection());
        cmd.createLeftOf(cursor.show());
        this.__controller.scrollHoriz();
      } else /* TODO: API needs better error reporting */;
    } else cursor.parent.write(cursor, cmd);
    if (ctrlr.blurred) cursor.hide().parent.blur();
    return this;
  };
  _.select = function () {
    const ctrlr = this.__controller;
    ctrlr.notify('move').cursor.insAtRightEnd(ctrlr.root);
    while (ctrlr.cursor[L]) ctrlr.selectLeft();
    return this;
  };
  _.clearSelection = function () {
    this.__controller.cursor.clearSelection();
    return this;
  };

  _.moveToDirEnd = function (dir) {
    this.__controller.notify('move').cursor.insAtDirEnd(dir, this.__controller.root);
    return this;
  };
  _.moveToLeftEnd = function () { return this.moveToDirEnd(L); };
  _.moveToRightEnd = function () { return this.moveToDirEnd(R); };

  _.keystroke = function (keys) {
    var keys = keys.replace(/^\s+|\s+$/g, '').split(/\s+/);
    for (let i = 0; i < keys.length; i += 1) {
      this.__controller.keystroke(keys[i], { preventDefault: noop });
    }
    return this;
  };
  _.typedText = function (text) {
    for (let i = 0; i < text.length; i += 1) this.__controller.typedText(text.charAt(i));
    return this;
  };
  _.dropEmbedded = function (pageX, pageY, options) {
    const clientX = pageX - $(window).scrollLeft();
    const clientY = pageY - $(window).scrollTop();

    const el = document.elementFromPoint(clientX, clientY);
    this.__controller.seek($(el), pageX, pageY);
    const cmd = Embed().setOptions(options);
    cmd.createLeftOf(this.__controller.cursor);
  };
  _.clickAt = function (clientX, clientY, target) {
    target = target || document.elementFromPoint(clientX, clientY);

    const ctrlr = this.__controller;
    const { root } = ctrlr;
    if (!jQuery.contains(root.jQ[0], target)) target = root.jQ[0];
    ctrlr.seek($(target), clientX + pageXOffset, clientY + pageYOffset);
    if (ctrlr.blurred) this.focus();
    return this;
  };
  _.ignoreNextMousedown = function (fn) {
    this.__controller.cursor.options.ignoreNextMousedown = fn;
    return this;
  };
```

출처: <http://docs.mathquill.com/en/latest/Api_Methods/>
