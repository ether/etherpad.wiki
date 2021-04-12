const eejs = require('ep_etherpad-lite/node/eejs/');
const settings = require('ep_etherpad-lite/node/utils/Settings');



exports.eejsBlock_editbarMenuRight = function (hook_name, args, cb) {
  args.content = eejs.content="<button>foo</button>";
  return cb();
};
