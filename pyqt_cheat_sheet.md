# PyQt / PySide6 Cheat Sheet

A concise reference for building Qt applications in Python using
**PySide6** and **PyQt5/PyQt6**.

## 1. Installation

PySide6: pip install PySide6

PyQt6: pip install PyQt6

## 2. Basic Window

    from PySide6.QtWidgets import QApplication, QWidget

    app = QApplication([])
    w = QWidget()
    w.setWindowTitle("Window")
    w.resize(400, 200)
    w.show()
    app.exec()

## 3. Signals & Slots

    from PySide6.QtCore import Signal, Slot, QObject

    class Worker(QObject):
        done = Signal(int)

        @Slot()
        def run(self):
            self.done.emit(42)

## 4. Common Widgets

    from PySide6.QtWidgets import QPushButton, QLabel, QLineEdit

## 5. Layouts

    layout = QVBoxLayout()
    layout.addWidget(widget)
    parent.setLayout(layout)

## 6. Loading .ui Files

PySide6: from PySide6 import QtUiTools loader = QtUiTools.QUiLoader() ui
= loader.load("ui_file.ui")

PyQt6: from PyQt6.uic import loadUi loadUi("ui_file.ui", self)

## 7. QTimer

    from PySide6.QtCore import QTimer
    timer = QTimer()
    timer.timeout.connect(callback)
    timer.start(1000)

## 8. Threads (QThread)

    class Worker(QObject):
        finished = Signal()
        def run(self):
            self.finished.emit()

## 9. File Dialogs

    from PySide6.QtWidgets import QFileDialog
    file, _ = QFileDialog.getOpenFileName(None, "Select", "", "All Files (*)")

## 10. Stylesheets

    app.setStyleSheet('QWidget { background: #2b2b2b; color: #e0e0e0; }')

## 11. Persistent Settings

    from PySide6.QtCore import QSettings
    s = QSettings("Company", "App")
    s.setValue("size", window.size())

## 12. Cross-Compatible Imports Wrapper

    try:
        from PySide6.QtWidgets import *
    except ImportError:
        from PyQt6.QtWidgets import *

## 13. Resources (qrc)

PySide6: pyside6-rcc assets.qrc -o assets_rc.py

PyQt: pyrcc6 assets.qrc -o assets_rc.py

## 14. Application Loop Notes

-   One QApplication.
-   Use threads for long ops.
-   UI updates in the main thread.

## 15. Menus & Actions

    action = QAction("Save", self)
    menu = self.menuBar().addMenu("File")

## 16. Custom Widgets

    class Box(QWidget):
        def paintEvent(self, event):
            p = QPainter(self)
            p.drawRect(self.rect())

## 17. Model/View Basics

    class Model(QAbstractTableModel):
        def rowCount(self, parent=None): return 5
