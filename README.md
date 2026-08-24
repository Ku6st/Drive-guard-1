# Drive-guard-1
from kivy.app import App
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.gridlayout import GridLayout
from kivy.uix.label import Label
from kivy.uix.button import Button
from kivy.uix.widget import Widget
from kivy.core.window import Window


class DriveGuardApp(App):

    def build(self):
        Window.size = (400, 700)

        root = BoxLayout(
            orientation="vertical",
            padding=15,
            spacing=10
        )

        # -------------------------
        # TITLE
        # -------------------------

        title = Label(
            text="DriveGuard",
            font_size=32,
            bold=True,
            size_hint_y=None,
            height=60
        )

        root.add_widget(title)

        subtitle = Label(
            text="Driver Assistance Prototype",
            font_size=16,
            size_hint_y=None,
            height=35
        )

        root.add_widget(subtitle)

        # -------------------------
        # SAFETY WARNING
        # -------------------------

        warning = Label(
            text=(
                "⚠ AI detections and distance estimates "
                "may be inaccurate.\n"
                "DriveGuard does NOT control the vehicle."
            ),
            font_size=14,
            size_hint_y=None,
            height=70
        )

        root.add_widget(warning)

        # -------------------------
        # STATUS GRID
        # -------------------------

        status = GridLayout(
            cols=2,
            spacing=8,
            size_hint_y=None,
            height=220
        )

        status.add_widget(Label(text="GPS"))
        self.gps_label = Label(text="Unavailable")
        status.add_widget(self.gps_label)

        status.add_widget(Label(text="Speed"))
        self.speed_label = Label(text="-- km/h")
        status.add_widget(self.speed_label)

        status.add_widget(Label(text="Destination"))
        self.destination_label = Label(text="None")
        status.add_widget(self.destination_label)

        status.add_widget(Label(text="Traffic Sign"))
        self.sign_label = Label(text="None detected")
        status.add_widget(self.sign_label)

        status.add_widget(Label(text="Pothole"))
        self.pothole_label = Label(text="None detected")
        status.add_widget(self.pothole_label)

        status.add_widget(Label(text="Voice"))
        self.voice_label = Label(text="Ready")
        status.add_widget(self.voice_label)

        status.add_widget(Label(text="Emergency"))
        self.emergency_label = Label(text="Normal")
        status.add_widget(self.emergency_label)

        root.add_widget(status)

        # -------------------------
        # CAMERA PLACEHOLDER
        # -------------------------

        camera_button = Button(
            text="LIVE CAMERA\n(Stage 6)",
            size_hint_y=None,
            height=100
        )

        root.add_widget(camera_button)

        # -------------------------
        # DESTINATION BUTTON
        # -------------------------

        destination_button = Button(
            text="Saved Destinations",
            size_hint_y=None,
            height=55
        )

        destination_button.bind(
            on_press=self.show_destinations
        )

        root.add_widget(destination_button)

        # -------------------------
        # I'M OK BUTTON
        # -------------------------

        self.ok_button = Button(
            text="I'M OK",
            size_hint_y=None,
            height=70
        )

        self.ok_button.bind(
            on_press=self.confirm_ok
        )

        root.add_widget(self.ok_button)

        return root

    def show_destinations(self, instance):
        self.destination_label.text = "Home / School / Hospital"

    def confirm_ok(self, instance):
        self.emergency_label.text = "Driver OK"


if __name__ == "__main__":
    DriveGuardApp().run()
