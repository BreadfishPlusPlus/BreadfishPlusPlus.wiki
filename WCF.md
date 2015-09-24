# [wcfDialog](https://github.com/WoltLab/WCF/blob/master/wcfsetup/install/files/js/WCF.js#L11035)
```javascript
let $dialog = $("element").wcfDialog({
    // dialog
    autoOpen: true,
    closable: true,
    closeButtonLabel: null,
    closeConfirmMessage: null,
    closeViaModal: true,
    hideTitle: false,
    modal: true,
    title: '',
    zIndex: 400,
		
    // event callbacks
    onClose: null,
    onShow: null
});
$dialog.wcfDialog("open");
$dialog.wcfDialog("close");
$dialog.wcfDialog("isOpen");
$dialog.wcfDialog("render");
$dialog.wcfDialog("open");
```