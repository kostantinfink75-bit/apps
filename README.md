// Road Dash: turn the crown to change lane, dodge the cars, trucks and barriers.
// wp2_sim: the same device code runs in the host simulator
#![cfg_attr(any(target_os = "none", wp2_sim), no_main, cfg_attr(target_os = "none", no_std))]

#[cfg_attr(not(target_os = "none"), allow(dead_code))]
mod logic;

#[cfg(not(any(target_os = "none", wp2_sim)))]
fn main() {}

#[cfg(any(target_os = "none", wp2_sim))]
mod device {
    use crate::logic::*;
    use cmf_wp2_app::{Api, BUTTON, CROWN, PAUSE, RESUME, TOUCH_DOWN};

    cmf_wp2_app::entry!(main);
    cmf_wp2_app::app_icon!(); // needs icon.svg next to Cargo.toml

    const HZ: u16 = 31; // the stock motor PWM frequency
    const FRAME_MS: u32 = 50; // 20 fps
    /// Flip if the crown steers the wrong way for you.
    const INVERT: bool = false;

    // RGB565
    const BLACK: u16 = 0x0000;
    const WHITE: u16 = 0xFFFF;
    const ROAD: u16 = 0x2104;
    const DASH: u16 = 0x8410;
    const GLASS: u16 = 0x1082;
    const PLAYER: u16 = 0x07FF; // cyan
    const CRASHED: u16 = 0xF800;
    const CARS: [u16; 3] = [0xF800, 0xFFE0, 0xF81F]; // red, yellow, magenta
    const TRUCK: u16 = 0xC618;
    const ORANGE: u16 = 0xFD20;
    const YELLOW: u16 = 0xFFE0;
    const GREEN: u16 = 0x07E0;
    const GREY: u16 = 0x8410;

    const ROAD_L: i32 = 98; // 3 lanes x 90 px, centred on 233
    const ROAD_W: i32 = 270;

    enum Screen {
        Title,
    }

    fn centre(api: &Api, y: i32, s: &str, c: u16) {
        api.text((233 - 8 * s.len() as i32) as i16, y as i16, s, c); // ASCII only
    }

    /// Top-down car. `front_top`: the front (white lights) points up.
    fn car(api: &Api, cx: i32, top: i32, w: i32, h: i32, body: u16, front_top: bool) {
        let x = cx - w / 2;
        for wy in [top + 8, top + h - 24] {
            r(api, x - 3, wy, 5, 16, BLACK);
            r(api, x + w - 2, wy, 5, 16, BLACK);
        }
        r(api, x, top, w, h, body);
        r(api, x + 5, top + h / 4, w - 10, h / 6, GLASS);
        r(api, x + 6, top + h * 11 / 16, w - 12, h / 9, GLASS);
        let (top_c, bot_c) = if front_top { (WHITE, CRASHED) } else { (CRASHED, WHITE) };
        r(api, x + 2, top + 2, 10, 4, top_c);
        r(api, x + w - 12, top + 2, 10, 4, top_c);
        r(api, x + 2, top + h - 6, 10, 4, bot_c);
        r(api, x + w - 12, top + h - 6, 10, 4, bot_c);
    }

    fn barrier(api: &Api, cx: i32, top: i32) {
        let x = cx - 36;
        r(api, x, top, 72, 26, ORANGE);
        for i in 0..4 {
            r(api, x + 6 + i * 17, top + 4, 9, 18, WHITE);
        }
    }

    /// Black screen and white road edges. Drawn once per screen, not per frame.
    fn draw_bg(api: &Api) {
        r(api, 0, 0, 466, 466, BLACK);
        r(api, ROAD_L - 6, 0, 6, 466, WHITE);
        r(api, ROAD_L + ROAD_W, 0, 6, 466, WHITE);
    }

    /// The moving part: road, dashes, obstacles, player. Only the road interior is repainted.
    fn draw_scene(api: &Api, g: &Game) {
        r(api, ROAD_L, 0, ROAD_W, 466, ROAD);
        for k in 0..7 {
            let y = g.scroll + k * DASH_PERIOD - DASH_PERIOD;
            r(api, CX - 45 - 3, y, 6, 40, DASH);
            r(api, CX + 45 - 3, y, 6, 40, DASH);
        }
        for o in g.obs.iter().filter(|o| o.active) {
            let cx = lane_x(o.lane);
            match o.kind {
                KIND_BARRIER => barrier(api, cx, o.y),
                KIND_TRUCK => car(api, cx, o.y, 50, 110, TRUCK, false),
                k => car(api, cx, o.y, 44, 70, CARS[k as usize % 3], false),
            }
        }
        let body = if g.alive { PLAYER } else { CRASHED };
        car(api, g.px, PLAYER_Y, PLAYER_W, PLAYER_H, body, true);
    }

    fn draw_frame(api: &Api, g: &Game) {
        draw_scene(api, g);
        let mut buf = [0u8; 24];
        let t = line("SCORE ", g.score, &mut buf);
        r(api, 158, 34, 150, 24, BLACK);
        centre(api, 38, t, WHITE);
        api.show();
    }

    fn render(api: &Api, g: &Game, screen: &Screen, best: u32) {
        draw_bg(api);
        draw_scene(api, g);
        let mut buf = [0u8; 24];
        match screen {
            Screen::Title => {
                r(api, 103, 128, 260, 124, BLACK);
                centre(api, 140, "ROAD DASH", YELLOW);
                centre(api, 168, line("BEST ", best, &mut buf), GREY);
                centre(api, 196, "CROWN STEERS", WHITE);
                centre(api, 224, "TAP TO START", GREEN);
            }
            Screen::Over { new_best } => {
                r(api, 103, 120, 260, 132, BLACK);
                centre(api, 132, "CRASH!", CRASHED);
                centre(api, 162, line("SCORE ", g.score, &mut buf), WHITE);
                if *new_best {
                    centre(api, 190, "NEW BEST!", YELLOW);
                } else {
                    centre(api, 190, line("BEST ", best, &mut buf), GREY);
                }
                centre(api, 226, "TAP TO RETRY", GREEN);
            }
        }
        api.show();
    }

    // ---- helpers -------------------------------------------------------

    fn until(t: u32, now: u32) -> u32 {
        (t.wrapping_sub(now) as i32).max(0) as u32
    }

    fn buzz(api: &Api, off: &mut Option<u32>, duty: u16, ms: u32) {
        if api.vibrate(duty, HZ) == 0 {
            *off = Some(api.now().wrapping_add(ms));
        } else {
            api.vibrate(0, HZ); // -4: clear the lock, skip this one
        }
    }

    // true on RESUME, false on BUTTON
    fn paused(api: &Api) -> bool {
        api.vibrate(0, HZ);
        loop {
            match api.event(u32::MAX).map(|e| e.kind) {
                Some(RESUME) => return true,
                Some(BUTTON) => return false,
                _ => {}
            }
        }
    }

    fn load_best(api: &Api) -> u32 {
        let mut buf = [0u8; 6];
        if api.load(&mut buf) == 6 {
            decode_best(&buf)
        } else {
            0
        }
    }

    fn save_best(api: &Api, best: u32) {
        let mut buf = [0u8; 6];
        encode_best(best, &mut buf);
        api.save(&buf);
    }

    // true = start a run, false = leave the app
    fn wait_start(api: &Api, ignore_ms: u32, g: &Game, screen: &Screen, best: u32) -> bool {
        let t0 = api.now();
        loop {
            let Some(e) = api.event(u32::MAX) else { continue };
            match e.kind {
                BUTTON => return false,
                PAUSE => {
                    if !paused(api) {
                        return false;
                    }
                    render(api, g, screen, best);
                }
                TOUCH_DOWN | CROWN if api.now().wrapping_sub(t0) >= ignore_ms => return true,
                _ => {}
            }
        }
    }

    // ---- the game loop -------------------------------------------------

    fn play(api: &Api) -> Run {
        let mut g = Game::new(api.now());
        let mut next = api.now();
        let mut buzz_off: Option<u32> = None;
        let mut crash_end = 0u32;
        draw_bg(api);
        loop {
            let now = api.now();
            let mut wait = until(next, now);
            if let Some(t) = buzz_off {
                wait = wait.min(until(t, now));
            }
            if let Some(e) = api.event(wait) {
                match e.kind {
                    BUTTON => {
                        api.vibrate(0, HZ);
                        return Run::Exit;
                    }
                    PAUSE => {
                        buzz_off = None;
                        if !paused(api) {
                            return Run::Exit;
                        }
                        draw_bg(api);
                        next = api.now();
                    }
                    CROWN if g.alive => {
                        let d = if INVERT { -(e.delta as i32) } else { e.delta as i32 };
                        let before = g.lane;
                        g.steer(d);
                        if g.lane != before {
                            buzz(api, &mut buzz_off, 250, 12);
                        }
                    }
                    // handy in the simulator: tap the left/right half to steer
                    TOUCH_DOWN if g.alive => g.steer(if e.x < 233 { -1 } else { 1 }),
                    _ => {}
                }
            }

            let now = api.now();
            if let Some(t) = buzz_off {
                if until(t, now) == 0 {
                    api.vibrate(0, HZ);
                    buzz_off = None;
                }
            }
            if until(next, now) == 0 {
                next = now.wrapping_add(FRAME_MS);
                if g.alive {
                    if g.step().crashed {
                        buzz(api, &mut buzz_off, 1000, 300);
                        crash_end = now.wrapping_add(900);
                    }
                } else if until(crash_end, now) == 0 {
                    return Run::Over(g);
                }
                draw_frame(api, &g);
            }
        }
    }

    fn main(api: &'static Api) -> i32 {
        let mut best = load_best(api);
        let mut g = Game::new(api.now());
        let mut screen = Screen::Title;
        loop {
            render(api, &g, &screen, best);
            let ignore = if matches!(screen, Screen::Title) { 0 } else { 700 };
            if !wait_start(api, ignore, &g, &screen, best) {
                break;
            }
            match play(api) {
                Run::Exit => break,
                Run::Over(done) => {
                    let new_best = done.score > best;
                    if new_best {
                        best = done.score;
                        save_best(api, best);
                    }
                    screen = Screen::Over { new_best };
                    g = done;
                }
            }
        }
        api.vibrate(0, HZ);
        0
    }
}

