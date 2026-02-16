                                ***********************************************
                                ANGULAR
                                ***********************************************
                                ng new iskola
				                        ng new iskola --style=css --routing=true

                                npm install bootstrap

                                //angular.json módosítása
                                "styles": [
                                "node_modules/bootstrap/dist/css/bootstrap.min.css",
                                "src/styles.css"
                                ]

                                app.html felesleges elemeinek törlése, csak ez a sor maradjon benne

                                ________________________________________
                                2️⃣ Angular – HttpClient modul importálása
                                ***********************************************
                                No Standalone
                                ***********************************************
                                Először győződj meg róla, hogy az Angular projektedben az HttpClientModule importálva van:
                                // app.module.ts
                                import { HttpClientModule } from '@angular/common/http';

                                @NgModule({
                                imports: [
                                    // más modulok...
                                    HttpClientModule
                                ],
                                })
                                export class AppModule { }

                                ***********************************************
                                Standalone
                                ***********************************************
                                // app.config.ts
                                import { ApplicationConfig } from '@angular/core';
                                import { provideRouter } from '@angular/router';
                                import { provideHttpClient } from '@angular/common/http';
                                import { routes } from './app.routes';

                                export const appConfig: ApplicationConfig = {
                                providers: [
                                    provideRouter(routes),
                                    provideHttpClient() // ⬅️ IGEN, IDE KELL TENNI!
                                ]
                                };

                                // main.ts
                                import { bootstrapApplication } from '@angular/platform-browser';
                                import { AppComponent } from './app/app.component';
                                import { appConfig } from './app.config';

                                bootstrapApplication(AppComponent, appConfig);


                                ***********************************************
                                Service
                                ng g s services/api.ts
                                ***********************************************
                                import { HttpClient } from '@angular/common/http';
                                import { Injectable } from '@angular/core';
                                import { Observable } from 'rxjs';

                                @Injectable({
                                providedIn: 'root',
                                })
                                export class Api {
                                private readonly baseUrl = 'http://localhost:8000/api';

                                constructor(private http: HttpClient) {}

                                // -----------------------
                                // OSZTÁLYOK (READ)
                                // -----------------------
                                getOsztalyok(): Observable<any> {
                                    return this.http.get<any>(`${this.baseUrl}/school_class`);
                                }
                                // -----------------------
                                // DIÁKOK (CRUD)
                                // -----------------------
                                getDiakok(): Observable<any> {
                                    return this.http.get<any>(`${this.baseUrl}/student`);
                                }

                                getDiakById(id: number): Observable<any> {
                                    return this.http.get<any>(`${this.baseUrl}/student/${id}`);
                                }

                                createDiak(payload: any): Observable<any> {
                                    return this.http.post<any>(`${this.baseUrl}/student`, payload);
                                }
                                updateDiak(id: number, payload: any): Observable<any> {
                                    return this.http.put<any>(`${this.baseUrl}/student/${id}`, payload);
                                }
                                deleteDiak(id: number): Observable<any> {
                                    return this.http.delete<any>(`${this.baseUrl}/student/${id}`);
                                }
                                }

                                ***********************************************
                                Models
                                ng generate interface models/diak ...
                                ***********************************************

                                export interface Diak {
                                id: number;
                                vezeteknev: string;
                                keresztnev: string;
                                email: string;
                                osztaly_id: number;
                                osztaly_nev: string;
                                szuletesi_datum: string | null;
                                }

                                export interface Osztaly {
                                id: number,
                                nev: string
                                }
                                
                                ***********************************************
                                Components
                                ng g c components/diak ...
                                ***********************************************
                                TS
				
                                import { Component, OnInit } from '@angular/core';
                                import { CommonModule } from '@angular/common';
                                import { Api } from '../../services/api';
                                import { RouterModule } from '@angular/router';

                                @Component({
                                selector: 'app-diakok-lista',
                                imports: [CommonModule, RouterModule],
                                templateUrl: './diakok-lista.html',
                                styleUrl: './diakok-lista.css',
                                })
                                export class DiakokLista implements OnInit {
                                diakok: any[] = [];
                                loading = false;
                                error = '';
                                constructor(private api: Api) {}
                                ngOnInit(): void {
                                    this.loadDiakok();
                                }
                                loadDiakok(): void {
                                    this.loading = true;
                                    this.error = '';
                                    this.api.getDiakok().subscribe({
                                    next: (res) => {
                                        this.diakok = res.data;
                                        this.loading = false;
                                    },
                                    error: () => {
                                        this.error = 'Hiba történt a diákok betöltésekor.';
                                        this.loading = false;
                                    },
                                    });
                                }

                                //Tanuló törlése, így ehhez a funkcióhoz nem kell külön komponens
                                deleteDiak(id: number): void {
                                    if (!confirm('Biztosan törlöd a kiválasztott diákot?')) return;
                                    this.api.deleteDiak(id).subscribe({
                                    next: () => {
                                        // újratöltjük a listát, hogy azonnal eltűnjön a sor
                                        this.loadDiakok();
                                    },
                                    error: () => {
                                        alert('Hiba történt a törlés során.');
                                    },
                                    });
                                }
                                }

				                HTML

                                div class="container mt-4">
                                    h2 class="mb-3">Diákok listája</h2>
                                    table class="table table-striped table-bordered table-hover">
                                        thead class="table-dark">
                                            tr>
                                                th>#</th>
                                                th>Vezetéknév</th>
                                                th>Keresztnév</th>
                                                th>Email</th>
                                                th>Osztály</th>
                                                th>Születési dátum</th>
                                                th style="width: 160px;">Műveletek</th>
                                            /tr>
                                        /thead>
                                        tbody>
                                            tr *ngFor="let d of diakok; let i = index">
                                                td>{{ i + 1 }}</td>
                                                td>{{ d.vezeteknev }}</td>
                                                td>{{ d.keresztnev }}</td>
                                                td>{{ d.email }}</td>
                                                td>{{ d.osztaly_nev }}</td>
                                                td>{{ d.szuletesi_datum }}</td>
                                                td>
                                                    button class="btn btn-sm btn-warning me-2" [routerLink]="['/diakszerkesztes', d.id]">
                                                        Szerkesztés
                                                    /button>
                                                    button class="btn btn-sm btn-danger" (click)="deleteDiak(d.id)">
                                                        Törlés
                                                    /button>
                                                /td>
                                            /tr>
                                        /tbody>
                                    /table>
                                /div>


				                TS

                                import { CommonModule } from '@angular/common';
                                import { Component, OnInit } from '@angular/core';
                                import { FormsModule } from '@angular/forms';
                                import { Osztaly } from '../../models/osztaly';
                                import { Api } from '../../services/api';
                                import { RouterLink } from '@angular/router';

                                @Component({
                                selector: 'app-diak-letrehozas',
                                imports: [CommonModule, FormsModule, RouterLink],
                                templateUrl: './diak-letrehozas.html',
                                styleUrl: './diak-letrehozas.css',
                                })
                                export class DiakLetrehozas implements OnInit {
                                // Osztályok a legördülőhöz
                                osztalyok: Osztaly[] = [];
                                // Egyszerű "űrlapmodell" (template-driven irány, FormsModule majd később)
                                form = {
                                    vezeteknev: '',
                                    keresztnev: '',
                                    email: '',
                                    osztaly_id: 0,
                                    szuletesi_datum: '', // üres string is ok (backend null-ként kezeli, ha üresen küldjük vagy kihagyjuk)
                                };
                                constructor(private api: Api) {}
                                ngOnInit(): void {
                                    this.loadOsztalyok();
                                }
                                loadOsztalyok(): void {
                                    this.api.getOsztalyok().subscribe({
                                    next: (res) => {
                                        this.osztalyok = res.data;
                                    },
                                    error: () => {
                                        alert('Nem sikerült betölteni az osztályokat.');
                                    },
                                    });
                                }
                                createDiak(): void {
                                    // Minimál validáció (HTML-ben is lesz required)
                                    if (
                                    !this.form.vezeteknev ||
                                    !this.form.keresztnev ||
                                    !this.form.email ||
                                    this.form.osztaly_id <= 0
                                    ) {
                                    alert('Töltsd ki a kötelező mezőket!');
                                    return;
                                    }
                                    // Payload összeállítás: ha a dátum üres, küldjük null-ként
                                    const payload = {
                                    vezeteknev: this.form.vezeteknev.trim(),
                                    keresztnev: this.form.keresztnev.trim(),
                                    email: this.form.email.trim(),
                                    osztaly_id: Number(this.form.osztaly_id),
                                    szuletesi_datum: !this.form.szuletesi_datum ? null : this.form.szuletesi_datum.trim(),
                                    };
                                    this.api.createDiak(payload).subscribe({
                                    next: () => {
                                        alert('Sikeres mentés!');
                                        // Űrlap ürítése
                                        this.form = {
                                        vezeteknev: '',
                                        keresztnev: '',
                                        email: '',
                                        osztaly_id: 0,
                                        szuletesi_datum: '',
                                        };
                                    },
                                    error: () => {
                                        alert('Hiba történt a mentés során (email lehet, hogy már foglalt).');
                                    },
                                    });
                                }
                                }

                                HTML

                                div class="container mt-4">
                                    div class="card bg-dark text-light border-secondary">
                                        div class="card-body">
                                            h2 class="card-title mb-4">Új diák felvétele</h2>
                                            form (ngSubmit)="createDiak()">
                                                !-- Vezetéknév + Keresztnév -->
                                                div class="row g-3 mb-3">
                                                    div class="col-md-6">
                                                        div class="form-floating">
                                                            input type="text" class="form-control" id="vezeteknev" placeholder="Vezetéknév" required
                                                                name="vezeteknev" [(ngModel)]="form.vezeteknev" />
                                                            label for="vezeteknev">Vezetéknév</label>
                                                        /div>
                                                    /div>
                                                    div class="col-md-6">
                                                        div class="form-floating">
                                                            input type="text" class="form-control" id="keresztnev" placeholder="Keresztnév" required
                                                                name="keresztnev" [(ngModel)]="form.keresztnev" />
                                                            label for="keresztnev">Keresztnév</label>
                                                        /div>
                                                    /div>
                                                /div>
                                                !-- Email -->
                                                div class="form-floating mb-3">
                                                    input type="email" class="form-control" id="email" placeholder="Email" required name="email"
                                                        [(ngModel)]="form.email" />
                                                    label for="email">Email</label>
                                                /div>
                                                !-- Osztály -->
                                                div class="form-floating mb-3">
                                                    select class="form-select" id="osztaly" required name="osztaly_id" [(ngModel)]="form.osztaly_id">
                                                        option value="" disabled>Válassz osztályt</option>
                                                        option *ngFor="let o of osztalyok" [value]="o.id">
                                                            {{ o.nev }}
                                                        /option>
                                                    /select>
                                                    label for="osztaly">Osztály</label>
                                                /div>
                                                !-- Születési dátum -->
                                                div class="form-floating mb-4">
                                                    input type="date" class="form-control" id="szuletesiDatum" placeholder="Születési dátum"
                                                        name="szuletesi_datum" [(ngModel)]="form.szuletesi_datum" />
                                                    label for="szuletesiDatum">Születési dátum</label>
                                                /div >
                                                div class="d-flex gap-3">
                                                    button type="submit" class="btn btn-primary flex-fill">
                                                        Mentés
                                                    /button>
                                                    button type="button" class="btn btn-danger flex-fill" [routerLink]="['/']">
                                                        Mégse
                                                    /button>
                                                /div>
                                            /form>
                                        /div>
                                    /div>
                                /div>

                                TS

                                import { CommonModule } from '@angular/common';
                                import { Component, OnInit } from '@angular/core';
                                import { Api } from '../../services/api';
                                import { FormsModule } from '@angular/forms';
                                import { Osztaly } from '../../models/osztaly';
                                import { ActivatedRoute, Router, RouterLink } from '@angular/router';

                                @Component({
                                selector: 'app-diak-szerkesztes',
                                imports: [CommonModule, FormsModule],
                                templateUrl: './diak-szerkesztes.html',
                                styleUrl: './diak-szerkesztes.css',
                                })
                                export class DiakSzerkesztes implements OnInit {
                                diakId = 0;
                                osztalyok: Osztaly[] = [];
                                // Ugyanaz az űrlapmodell, mint létrehozásnál
                                form = {
                                    vezeteknev: '',
                                    keresztnev: '',
                                    email: '',
                                    osztaly_id: 0,
                                    szuletesi_datum: '',
                                };
                                constructor(
                                    private api: Api,
                                    private route: ActivatedRoute,
                                    private router: Router,
                                ) {}
                                ngOnInit(): void {
                                    // ID kiolvasása az URL-ből
                                    this.diakId = Number(this.route.snapshot.paramMap.get('id'));
                                    if (!this.diakId) {
                                    alert('Hiányzó diák azonosító.');
                                    this.router.navigate(['/']);
                                    return;
                                    }
                                    this.loadOsztalyok();
                                    this.loadDiak();
                                }
                                loadOsztalyok(): void {
                                    this.api.getOsztalyok().subscribe({
                                    next: (res) => {
                                        this.osztalyok = res.data;
                                    },
                                    error: () => {
                                        alert('Nem sikerült betölteni az osztályokat.');
                                    },
                                    });
                                }
                                loadDiak(): void {
                                    this.api.getDiakById(this.diakId).subscribe({
                                    next: (res) => {
                                        const d = res.data;
                                        // űrlap előtöltése
                                        this.form = {
                                        vezeteknev: d.vezeteknev,
                                        keresztnev: d.keresztnev,
                                        email: d.email,
                                        osztaly_id: d.osztaly_id,
                                        szuletesi_datum: d.szuletesi_datum ?? '',
                                        };
                                    },
                                    error: () => {
                                        alert('A diák adatai nem tölthetők be.');
                                        this.router.navigate(['/']);
                                    },
                                    });
                                }
                                updateDiak(): void {
                                    if (
                                    !this.form.vezeteknev ||
                                    !this.form.keresztnev ||
                                    !this.form.email ||
                                    this.form.osztaly_id <= 0
                                    ) {
                                    alert('Töltsd ki a kötelező mezőket!');
                                    return;
                                    }
                                    const payload = {
                                    vezeteknev: this.form.vezeteknev.trim(),
                                    keresztnev: this.form.keresztnev.trim(),
                                    email: this.form.email.trim(),
                                    osztaly_id: Number(this.form.osztaly_id),
                                    szuletesi_datum: this.form.szuletesi_datum === '' ? null : this.form.szuletesi_datum,
                                    };
                                    this.api.updateDiak(this.diakId, payload).subscribe({
                                    next: () => {
                                        alert('Sikeres módosítás.');
                                        this.router.navigate(['/']);
                                    },
                                    error: () => {
                                        alert('Hiba történt a módosítás során.');
                                    },
                                    });
                                }
                                }

                                HTML

                                div class="container mt-4">
                                    div class="card bg-dark text-light border-secondary">
                                        div class="card-body">
                                            h2 class="card-title mb-4">Diák szerkesztése</h2>
                                            form (ngSubmit)="updateDiak()">
                                                !-- Vezetéknév + Keresztnév -->
                                                div class="row g-3 mb-3">
                                                    div class="col-md-6">
                                                        div class="form-floating">
                                                            input type="text" class="form-control" id="vezeteknev" placeholder="Vezetéknév" required
                                                                name="vezeteknev" [(ngModel)]="form.vezeteknev" />
                                                            label for="vezeteknev">Vezetéknév</label>
                                                        /div>
                                                    /div>
                                                    div class="col-md-6">
                                                        div class="form-floating">
                                                            input type="text" class="form-control" id="keresztnev" placeholder="Keresztnév" required
                                                                name="keresztnev" [(ngModel)]="form.keresztnev" />
                                                            label for="keresztnev">Keresztnév</label>
                                                        /div>
                                                    /div>
                                                /div>
                                                !-- Email -->
                                                div class="form-floating mb-3">
                                                    input type="email" class="form-control" id="email" placeholder="Email" required name="email"
                                                        [(ngModel)]="form.email" />
                                                    label for="email">Email</label>
                                                /div>
                                                !-- Osztály -->
                                                div class="form-floating mb-3">
                                                    select class="form-select" id="osztaly" required name="osztaly_id" [(ngModel)]="form.osztaly_id">
                                                        option value="" disabled>Válassz osztályt</option>
                                                        option *ngFor="let o of osztalyok" [value]="o.id">
                                                            {{ o.nev }}
                                                        /option>
                                                    /select>
                                                    label for="osztaly">Osztály</label>
                                                /div>
                                                !-- Születési dátum -->
                                                div class="form-floating mb-4">
                                                    input type="date" class="form-control" id="szuletesiDatum" placeholder="Születési dátum"
                                                        name="szuletesi_datum" [(ngModel)]="form.szuletesi_datum" />
                                                    label for="szuletesiDatum">Születési dátum</label>
                                                /div>
                                                !-- Mentés gomb -->
                                                button type="submit" class="btn btn-primary w-100">
                                                    Mentés
                                                /button>
                                            /form>
                                        /div>
                                    /div>
                                /div>

                                ***********************************************
                                app.html
                                ***********************************************
                                !-- Felső navigáció -->
                                nav class="navbar navbar-expand navbar-dark bg-dark">
                                    div class="container-fluid">
                                        span class="navbar-brand">
                                            Iskola – Diákok
                                        /span>
                                        div class="ms-auto">
                                            a class="btn btn-primary" routerLink="/diakletrehozas">
                                                + Új diák
                                            /a>
                                        /div>
                                    /div>
                                /nav>
                                !-- Oldaltartalom -->
                                div class="container-fluid mt-3">
                                    router-outlet></router-outlet>
                                /div>

                                ________________________________________
                                *******************************************
                                Route app.routes.ts
                                *******************************************
                                import { Routes } from '@angular/router';
                                import { DiakokLista } from './components/diakok-lista/diakok-lista';
                                import { DiakSzerkesztes } from './components/diak-szerkesztes/diak-szerkesztes';
                                import { DiakLetrehozas } from './components/diak-letrehozas/diak-letrehozas';
                                import { Hiba } from './components/hiba/hiba';

                                export const routes: Routes = [
                                { path: '', component: DiakokLista},
                                { path: 'diakszerkesztes/:id', component: DiakSzerkesztes},
                                { path: 'diakletrehozas', component: DiakLetrehozas},
                                { path: '**', component: Hiba }
                                ];

                                ________________________________________
                                3️⃣ Service létrehozása az API híváshoz
                                Angularban érdemes service-ben kezelni az API hívásokat:
                                // user.service.ts
                                import { Injectable } from '@angular/core';
                                import { HttpClient } from '@angular/common/http';
                                import { Observable } from 'rxjs';

                                @Injectable({
                                providedIn: 'root'
                                })
                                export class UserService {
                                private apiUrl = 'http://localhost:8000/api/users'; // Laravel API URL

                                constructor(private http: HttpClient) {}

                                getUsers(): Observable<any> {
                                    return this.http.get(this.apiUrl);
                                }
                                }
                                ________________________________________
                                4️⃣ Komponensben az adatok lekérése

                                ***********************************************
                                No Standalone
                                ***********************************************
                                // users.component.ts
                                import { Component, OnInit } from '@angular/core';
                                import { UserService } from './user.service';

                                @Component({
                                selector: 'app-users',
                                templateUrl: './users.component.html'
                                styleUrl: './users.component.css'
                                })
                                export class UsersComponent implements OnInit {
                                users: any[] = []; // ide töltjük az adatokat

                                constructor(private userService: UserService) {}

                                ngOnInit(): void {
                                    this.userService.getUsers().subscribe({
                                    next: (data) => {
                                        this.users = data; // itt töltjük a változóba
                                    },
                                    error: (err) => {
                                        console.error('Hiba az adatok lekérésekor:', err);
                                    }
                                    });
                                }
                                }
                                ***********************************************
                                Standalone
                                ***********************************************
                                // users.component.ts
                                import { Component, OnInit } from '@angular/core';
                                import { CommonModule } from '@angular/common';
                                import { UserService } from './user.service';

                                @Component({
                                selector: 'app-users',
                                standalone: true,
                                imports: [CommonModule],
                                templateUrl: './users.component.html'
                                styleUrl: './users.component.css'
                                })
                                export class UsersComponent implements OnInit {

                                users: any[] = [];

                                constructor(private userService: UserService) {}

                                ngOnInit(): void {
                                    this.userService.getUsers().subscribe({
                                    next: (data) => {
                                        this.users = data;
                                    },
                                    error: (err) => {
                                        console.error('Hiba az adatok lekérésekor:', err);
                                    }
                                    });
                                }
                                }
                                
                                ________________________________________
                                5️⃣ Template-ben a megjelenítés
                                <!-- users.component.html -->
                                ul>
                                li *ngFor="let user of users">
                                    {{ user.name }} - {{ user.email }}
                                /li>
                                /ul>


                                
                                
                                
                                ***********************************************
                                LARAVEL
                                ***********************************************

                                laravel new project_neve
				                php artisan install:api

                                Migrations php

                                    $table->charset('utf8');
                                    $table->collation('utf8_hungarian_ci');

                                    $table->string('nev')->unique();
                                    
                                    $table->foreignIdFor(category::class)->nullable()->constrained();

                                Models

                                    //!!!!jelen esetben category_akarmire kell hivatkozni a Resourceban és a Controllerben
                                    public function category_akarmi(): BelongsTo    
                                    {
                                        return $this->belongsTo(category::class, foreignKey:'az id neve');  //csak akkor kell foreignKey, ha a key nem a tábla nevéből ered pl. categories táblára hivatkozó category_id
                                    }
                                    
                                        public function products(): HasMany
                                    {
                                        return $this->hasMany(product::class, foreignKey:'az id neve');   //csak akkor kell foreignKey, ha a key nem a tábla nevéből ered pl. categories táblára hivatkozó category_id
                                    }
                                    
                                    //Ha nem konvencionális elnevezést használunk, akkor a tábla nevét vagy a primary key-t is itt tudjuk megadni:
                                    protected $table = 'valami';
                                    protected primaryKey = 'valami';

                                    //Dátum esetén
                                        protected function casts(): array
                                    {
                                        return [
                                            'szuletesi_datum' => 'date:Y-m-d',
                                        ];
                                    }
                                    
                                Request

                                    'name' => ['required' , 'string', 'max:255', 'min:1'],
                                    'description' => ['sometimes'],
                                    'stock' => ['sometimes', 'integer', 'min:0',  'max:1000'],
                                    'price' => ['sometimes', 'integer', 'min:0'],
                                    'imageUrl' => ['sometimes','unique:products,imageUrl'],
                                    'category_id' => ['nullable', Rule::exists('categories', 'id')],
                                    
                                    public function messages()
                                    {
                                        return [
                                            "price.min" =>  "Negarív ár nem értelmezett",
                                        ];
                                    }

                                    // dátumnál a sometimes mellé kell a nullable is
                                    'szuletesi_datum' => ['sometimes', 'nullable',  'date'],

                                Resource

                                    'id' => $this->id,
                                    'name' => $this->name,
                                    'description' => $this->description,
                                    'stock' => $this->stock,
                                    'price' => $this->price,
                                    'imageUrl' => $this->whenNotNull($this->imageUrl),

                                    'category_id' => $this->category_id,

                                    'category' => new categoryResource($this->whenLoaded('category_akarmi')),

                                    // has many-nél collection-t kell visszaadni!!!!!
                                    'diak' => studentResource::collection($this->whenLoaded('students')),

                                    //ha dátum nullable, kell a ?
                                    'szuletesi_datum' => $this->szuletesi_datum?->format('Y-m-d'),
                                    
                                Controller

                                    //ha a teljes listában is meg kell jeleníteni az altáblát
                                    
                                    public function index()
                                    {
                                        return productResource::collection(product::with('category')->get());
                                    }
                                    
                                    //egyedlistában az altábla megjelenítése
                                    
                                    public function show(product $product)
                                    {
                                        return new productResource($product->load('category_akarmi'));
                                    }
                                    
                                    //ha státuszkódot is vissza kell küldeni
                                    
                                    public function destroy(category $category)
                                    {
                                        $category->delete();

                                        return response()->json("sikeres törlés", Response::HTTP_NO_CONTENT);
                                        
                                        vagy 
                                        
                                        return response()->json(data:"sikeres törlés", status:204);
                                    }

                                Route
                                    Route::apiResource('student', studentController::class);
                                    Route::apiResource('school_class', school_classController::class);
	


                                ***********************************************
                                GUI
                                ***********************************************

                                Microsoft.EntityFrameworkCore.Tools

                                MySql.EntityFrameworkCore

                                Scaffold-DbContext "server=localhost;database=db neve;user=root;" Mysql.EntityFrameworkCore -Project project neve

                                CommunityToolkit.Mvvm

                                ********************************************
                                Iskola
                                ********************************************
                                Student.cs

                                using System;
                                using System.Collections.Generic;

                                namespace iskola_gui;

                                public partial class Student
                                {
                                    public ulong Id { get; set; }

                                    public string Vezeteknev { get; set; } = null!;

                                    public string Keresztnev { get; set; } = null!;

                                    public string Email { get; set; } = null!;

                                    public DateTime? SzuletesiDatum { get; set; }

                                    public ulong OsztalyId { get; set; }

                                    public virtual SchoolClass Osztaly { get; set; } = null!;

                                    public Student() { }
                                    
                                    public Student(ulong id, string vezeteknev, string keresztnev, string email, DateTime? szuletesiDatum, ulong osztalyId, SchoolClass osztaly)
                                    {
                                        Id = id;
                                        Vezeteknev = vezeteknev;
                                        Keresztnev = keresztnev;
                                        Email = email;
                                        SzuletesiDatum = szuletesiDatum;
                                        OsztalyId = osztalyId;
                                        Osztaly = osztaly;
                                    }

                                    public override string? ToString()
                                    {
                                        return Vezeteknev+" "+Keresztnev;
                                    }
                                }
                                ******************************
                                SchoolClass.cs

                                using System;
                                using System.Collections.Generic;

                                namespace iskola_gui;

                                public partial class SchoolClass
                                {
                                    public ulong Id { get; set; }

                                    public string Nev { get; set; } = null!;

                                    public virtual ICollection<Student> Students { get; set; } = new List<Student>();

                                    public SchoolClass() { }

                                    public SchoolClass(ulong id, string nev, ICollection<Student> students)
                                    {
                                        Id = id;
                                        Nev = nev;
                                        Students = students;
                                    }
                                }
                                ************************************
                                ViewMosel.cs

                                ////EgyirĂˇnyĂş adatkĂ¶tĂ©s

                                namespace iskola_gui
                                {
                                    public class ViewModel
                                    {
                                        public ObservableCollection<Student> Students { get; set; }
                                        public ObservableCollection<SchoolClass> SchoolClasses { get; set; }

                                        public Student Kivalasztott { get; set; }
                                            
                                        public ViewModel()
                                        {
                                            using WpfIskolaContext adatbazis = new WpfIskolaContext();
                                            Students = new (adatbazis.Students); 
                                            SchoolClasses = new (adatbazis.SchoolClasses); 
                                        }
                                    }
                                }

                                ////KĂ©tirĂˇnyĂş adatkĂ¶tĂ©s

                                namespace iskola_gui
                                {
                                    internal partial class ViewModel:ObservableObject
                                    {
                                        [ObservableProperty]
                                        ObservableCollection<Student> students;
                                        
                                        [ObservableProperty]
                                        Student kivalasztott;

                                        [ObservableProperty]
                                        int darab;

                                        private readonly WpfIskolaContext db = new WpfIskolaContext();

                                        public ViewModel()
                                        {
                                            students = new ObservableCollection<Student>(db.Students);
                                        }

                                        // A CommunityToolkit ezt a metĂłdust automatikusan hĂ­vja,
                                        // amikor a Kivalasztott megvĂˇltozik
                                        partial void OnKivalasztottChanged(Student value)
                                        {
                                            if (value != null)
                                            {
                                                // Csak a kivĂˇlasztott diĂˇk OsztĂˇlyĂˇt tĂ¶lti be
                                                db.Entry(value).Reference(x => x.Osztaly).Load();
                                            }
                                        }
                                        [RelayCommand]
                                        public void Torles()
                                        {
                                            if (Kivalasztott == null)
                                                return;

                                            db.Students.Remove(Kivalasztott);
                                            db.SaveChanges();

                                            Students.Remove(Kivalasztott);
                                        }

                                        [RelayCommand]
                                        public void Szamolas()
                                        {
                                            if (Kivalasztott == null)
                                                return;

                                            Darab = db.Students.Count(x => x.OsztalyId == Kivalasztott.OsztalyId);
                                        }

                                        [RelayCommand]
                                        public void ExportStudentsJson()
                                        {
                                            var options = new JsonSerializerOptions
                                            {
                                                WriteIndented = true,
                                                Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping,
                                                ReferenceHandler = System.Text.Json.Serialization.ReferenceHandler.IgnoreCycles
                                            };

                                            var lista = Students.ToList();

                                            // csak pl. a 9A osztĂˇlyba jĂˇrĂłk
                                            var csak9A = Students
                                                .Where(x => x.Osztaly?.Nev == "9A")
                                                .ToList();

                                            string json = JsonSerializer.Serialize(lista, options);

                                            // fĂˇjl mentĂ©se
                                            File.WriteAllText("students.json", json, Encoding.UTF8);
                                        }
                                    }
                                }

                                *************************************
                                MainWindow.xaml

                                Window x:Class="iskola_gui.MainWindow"
                                        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                                        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                                        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
                                        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
                                        xmlns:local="clr-namespace:iskola_gui"
                                        mc:Ignorable="d"
                                        Title="Iskola" Height="450" Width="600">

                                    Window.DataContext>
                                    local:ViewModel/>
                                    /Window.DataContext>

                                    Grid>
                                        Grid.ColumnDefinitions>
                                            ColumnDefinition Width="1*"/>
                                            ColumnDefinition Width="2*"/>
                                        /Grid.ColumnDefinitions>

                                        ListBox
                                            Grid.Column="0"
                                            ItemsSource="{Binding Students}"
                                            SelectedItem="{Binding Kivalasztott}"/>

                                        StackPanel Grid.Column="1" Margin="10 0">
                                            Label Content="VezetĂ©knĂ©v"/>
                                            TextBox Text="{Binding Kivalasztott.Vezeteknev}"/>
                                            Label Content="KeresztnĂ©v"/>
                                            TextBox Text="{Binding Kivalasztott.Keresztnev}"/>
                                            Label Content="Email cĂ­m"/>
                                            TextBox Text="{Binding Kivalasztott.Email}"/>
                                            Label Content="SzĂĽletĂ©si dĂˇtum"/>
                                            TextBox Text="{Binding Kivalasztott.SzuletesiDatum}"/>
                                            Label Content="OsztĂˇly"/>
                                            TextBox Text="{Binding Kivalasztott.Osztaly.Nev}"/>
                                            Button 
                                                Content="TĂ¶rlĂ©s" 
                                                Margin="0 15"
                                                Command="{Binding TorlesCommand}"/>
                                            TextBox Text="{Binding Darab}"/>
                                            Button 
                                                Content="HĂˇnyan jĂˇrnak az aktuĂˇlis osztĂˇlyba?" 
                                                Margin="0 5"
                                                Command="{Binding SzamolasCommand }"/>
                                            Button 
                                                Content="MentĂ©s" 
                                                Margin="0 15"
                                                Command="{Binding ExportStudentsJsonCommand }"/>

                                        /StackPanel>

                                    /Grid>
                                /Window>




                                **************************************
                                realestate.cs
                                **************************************

                                namespace GUI;

                                public partial class Realestate
                                {
                                    public long Id { get; set; }

                                    public long CategoryId { get; set; }

                                    public long SellerId { get; set; }

                                    public string? Description { get; set; }

                                    public DateTime CreateAt { get; set; }

                                    public bool Freeofcharge { get; set; }

                                    public string ImageUrl { get; set; } = null!;

                                    public int? Area { get; set; }

                                    public int? Rooms { get; set; }

                                    public int? Floors { get; set; }

                                    public string? Latlong { get; set; }

                                    public virtual Category Category { get; set; } = null!;

                                    public virtual Seller Seller { get; set; } = null!;

                                    public override string ToString()
                                    {
                                        return $"URL: { ImageUrl}";
                                    }
                                }
                                ****************************************************
                                ViewModel.cs
                                ****************************************************
                                namespace GUI
                                {
                                    internal partial class ViewModel: ObservableObject
                                    {
                                        [ObservableProperty]
                                        ObservableCollection<Realestate> realestates;

                                        [ObservableProperty]
                                        Realestate kivalasztott;

                                        [ObservableProperty]
                                        int darab;

                                        public ViewModel() 
                                        {
                                            using IngatlanokContext adatbazis = new();
                                        
                                            realestates = new(adatbazis.Realestates);
                                        }

                                        [RelayCommand]
                                        public void Megszamol()
                                        {
                                            using IngatlanokContext db = new();

                                            Darab = db.Categories.Where(x => x.Id == Kivalasztott.CategoryId).Count();
                                        }

                                        [RelayCommand]
                                        public void Torles()
                                        {
                                            using IngatlanokContext db = new();

                                            db.Realestates.Remove(Kivalasztott);
                                        }
                                    }
                                }
                                *********************************************
                                MainWindows.xaml
                                *********************************************
                                Window x:Class="GUI.MainWindow"
                                        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                                        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                                        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
                                        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
                                        xmlns:local="clr-namespace:GUI"
                                        mc:Ignorable="d"
                                        Title="MainWindow" 
                                        Height="450" 
                                        Width="400">

                                    Window.DataContext>
                                        local:ViewModel/>
                                    /Window.DataContext>
                                    
                                    Grid>
                                        Grid.ColumnDefinitions>
                                            ColumnDefinition Width="1*"/>
                                            ColumnDefinition Width="2*"/>
                                        /Grid.ColumnDefinitions>

                                        ListBox
                                            Grid.Column="0"
                                            ItemsSource="{Binding Realestates}"
                                            SelectedItem="{Binding Kivalasztott}"
                                            />

                                        StackPanel Grid.Column="1" Margin="10">
                                            Label Content="LeĂ­rĂˇs"/>
                                            TextBox
                                                Text="{Binding Kivalasztott.ImageUrl}"/>
                                            
                                            Label Content="KategĂłria"/>
                                            TextBox
                                                Text="{Binding Kivalasztott.Latlong}"/>

                                            Button Content="BetĂ¶ltĂ©s" Margin="0,10,0,10" IsEnabled="False"/>
                                            Label/>
                                            
                                        /StackPanel>

                                    /Grid>
                                /Window>




                                ***********************************************
                                CLI
                                ***********************************************

                                ********************************************************
                                ingatlanok csv statikus metĂłdussal Ă©s konstruktorral is
                                ********************************************************
                                class Ad
                                {
                                    public int Id { get; set; }
                                    public int Rooms { get; set; }
                                    public string Latlong { get; set; }
                                    public int Floors { get; set; }
                                    public int Area { get; set; }
                                    public string Description { get; set; }
                                    public bool FreeOfCharge { get; set; }
                                    public string ImageUrl { get; set; }
                                    public DateOnly CreateAt { get; set; }
                                    public Seller Seller { get; set; }
                                    public Category Category { get; set; }

                                    public Ad(int id, int rooms, string latlong, int floors, int area, string description, bool freeOfCharge, string imageUrl, DateOnly createAt, Seller seller, Category category)
                                    {
                                        Id = id;
                                        Rooms = rooms;
                                        Latlong = latlong;
                                        Floors = floors;
                                        Area = area;
                                        Description = description;
                                        FreeOfCharge = freeOfCharge;
                                        ImageUrl = imageUrl;
                                        CreateAt = createAt;
                                        Seller = seller;
                                        Category = category;
                                    }

                                    public Ad(string sor) 
                                    {
                                        string[] h = sor.Split(';');

                                        Id = int.Parse(h[0]);
                                        Rooms = int.Parse(h[1]);
                                        Latlong = h[2];
                                        Floors = int.Parse(h[3]);
                                        Area = int.Parse(h[4]);
                                        Description = h[5];
                                        FreeOfCharge = h[6] == "1";
                                        ImageUrl = h[7];
                                        CreateAt = DateOnly.Parse( h[8]);
                                        Seller = new Seller(int.Parse(h[9]), h[10], h[11]);
                                        Category = new Category(int.Parse(h[12]), h[13]);
                                    }

                                    public static List<Ad> LoadFromCsv(string fajl)
                                    {
                                        var list = new List<Ad>();
                                        var sor = File.ReadAllLines(fajl).Skip(1);
                                        foreach (var item in sor)
                                        {            
                                                var hirdetes = item.Split(";");

                                            var adat = new Ad(int.Parse(hirdetes[0]),
                                                int.Parse(hirdetes[1]),
                                                hirdetes[2],
                                                int.Parse(hirdetes[3]),
                                                int.Parse(hirdetes[4]),
                                                hirdetes[5],
                                                hirdetes[6] == "1",
                                                hirdetes[7],
                                                DateOnly.Parse(hirdetes[8]),
                                                new Seller(int.Parse(hirdetes[9]), hirdetes[10], hirdetes[11]),
                                                new Category(int.Parse(hirdetes[12]), hirdetes[13]));
                                            
                                            list.Add(adat);
                                        }

                                    return list;
                                    }

                                    public double DistanceTo(double Lat, double Lng)
                                    {
                                        var lat = double.Parse(Latlong.Split(",").First().Replace(".",","));
                                        var lng = double.Parse(Latlong.Split(",").Last().Replace(".",","));


                                        var tavolsag = Math.Sqrt( (lat-Lat)*(lat-Lat) + (lng-Lng)*(lng-Lng)); 



                                        return tavolsag;
                                    }

                                }
                                ******************************************************************************
                                List<Ad> ads = 
                                    File
                                    .ReadAllLines ("realestates.csv")
                                    .Skip(1)
                                    .Select(x => new Ad(x))
                                    .ToList();

                                var fajl = "realestates.csv";

                                var hirdetesek = Ad.LoadFromCsv (fajl);

                                var atlag = hirdetesek
                                    .Where(x => x.Floors == 0)
                                    .Average(x => x.Area);

                                Console.WriteLine($"Ez a konstruktoros LINQ-val:{ads.Count}");

                                Console.WriteLine ($"Az ingatlanok terĂĽletĂ©nek Ăˇtlaga {Math.Round(atlag,2)} m2");

                                var legkozelebbi = hirdetesek
                                    .Where(x => x.FreeOfCharge)
                                    .OrderBy(x => x.DistanceTo(47.4164220114023, 19.066342425796986))
                                    .First();

                                Console.WriteLine ($"Az ĂłvodĂˇhoz legkĂ¶zelebb ingatlan adatai:");
                                Console.WriteLine ($"EladĂł neve: {legkozelebbi.Seller.Name}");
                                Console.WriteLine ($"TelefonszĂˇma: {legkozelebbi.Seller.Phone}");
                                Console.WriteLine ($"SzobĂˇk szĂˇma {legkozelebbi.Rooms}");

                                var options = new JsonSerializerOptions
                                {
                                    WriteIndented = true,
                                    Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping
                                };

                                var jsonAdat = JsonSerializer.Serialize(tomb, options);

                                File.WriteAllText("export.json", jsonAdat, Encoding.UTF8);
                                ******************************************************************************
                                egyszerĹ±sĂ­tett ingatlan csv
                                ******************************************************************************
                                class Ad
                                {
                                    public int Area { get; set; }
                                    public bool Charge { get; set; }
                                    public string Seller { get; set; }
                                    public Ad(int area, bool charge, string seller)
                                    {
                                        Area = area;
                                        Charge = charge;
                                        Seller = seller;
                                    }

                                    public Ad(string adatok)
                                    {
                                        string[] darabok = adatok.Split(";");       //65; 0; Budipa Piroska
                                        Area = int.Parse(darabok[0]);

                                        if (darabok[1] == "1")
                                        {
                                            Charge = true;
                                        }
                                        else
                                        {
                                            Charge = false;
                                        }
                                        Seller = darabok[2];
                                    }
                                }
                                ******************************************************************************

                                List<Ad> lista = File
                                    .ReadAllLines("simplified.csv")
                                    .Skip(1)
                                    .Select(sor => new Ad(sor))
                                    .ToList();

                                List<Ad> szurt = lista.
                                    Where(x => x.Charge).
                                    ToList();

                                var opcio = new JsonSerializerOptions()
                                {
                                    WriteIndented = true,
                                    PropertyNameCaseInsensitive = true,
                                };


                                string jsonAdat = JsonSerializer.Serialize(szurt, opcio);

                                File.WriteAllText("export.json", jsonAdat);

                                ******************************************************************************
                                ingatlanok json importtal
                                ******************************************************************************
                                public class Ad
                                {
                                    public int id { get; set; }
                                    public int rooms { get; set; }
                                    public string latLong { get; set; }
                                    public int floors { get; set; }
                                    public int area { get; set; }
                                    public string description { get; set; }
                                    public bool freeOfCharge { get; set; }
                                    public string imageUrl { get; set; }
                                    public Seller seller { get; set; }
                                    public Category category { get; set; }
                                    public DateTime createAt { get; set; }

                                    public double DistanceTo(double A, double B)
                                    {
                                        string egyik = latLong.Split(",").First();
                                        string masik = latLong.Split(",").Last();

                                        double a = double.Parse(egyik.Replace(".", ","));
                                        double b = double.Parse(masik.Replace(".", ","));

                                        double distance = Math.Sqrt((a - A) * (a - A) + (b - B) * (b - B));

                                        return distance;

                                    }

                                    public static List<Ad> LoadFromJson(string fajlnev)
                                    { 
                                        string tartalom = File.ReadAllText(fajlnev);
                                        List<Ad> lista = JsonSerializer.Deserialize<List<Ad>>(tartalom);

                                        return lista;

                                    }

                                    public static void SaveToJson(List<Ad> lista) 
                                    {
                                        var option = new JsonSerializerOptions() {
                                            WriteIndented = true,
                                            PropertyNameCaseInsensitive = true,
                                        };

                                        string jsonAdatok = JsonSerializer.Serialize(lista,option);
                                        File.WriteAllText("export.json", jsonAdatok);
                                    
                                    }
                                }
                                ******************************************************************************
                                List<Ad> lista =  Ad.LoadFromJson("realestates.json");

                                double atlag = lista
                                    .Where(x => x.floors == 0)
                                    .Average(x => x.area);

                                Console.WriteLine($"1. Ăˇtlag {atlag:N2}m2");

                                Console.WriteLine(lista.First().DistanceTo(44.5410485803319, 8.1516419487702));


                                var eredmeny = lista.
                                    Where(hirdetes => hirdetes.freeOfCharge)
                                    .OrderBy(hirdetes => hirdetes.DistanceTo(47.41,19.06))
                                    .First();

                                Console.WriteLine(eredmeny.seller.name);
                                ******************************************************************************
                                autĂłs csv importtal, listĂˇs kiiratĂˇssal
                                ******************************************************************************
                                public class Auto
                                {
                                    public int Id { get; set; }
                                    public string Brand { get; set; }
                                    public string Model { get; set; }
                                    public int Year { get; set; }
                                    public string Color { get; set; }
                                    public int SoldPcs { get; set; }
                                    public int Price { get; set; }

                                    public Auto(int id, string brand, string model, int year, string color, int soldpcs, int price)
                                    {
                                        Id = id;
                                        Brand = brand;
                                        Model = model;
                                        Year = year;
                                        Color = color;
                                        SoldPcs = soldpcs;
                                        Price = price;
                                    }

                                    public static List<Auto> ReadFromCsv(string fajl)
                                    {
                                        var list = new List<Auto>();
                                        var autok = File
                                            .ReadAllLines(fajl)
                                            .Skip(1);

                                        foreach (var sor in autok)
                                        {
                                            string[] a = sor.Split(';');
                                            
                                            var id = int.Parse(a[0]);
                                            var brand = a[1];
                                            var model = a[2];
                                            var year = int.Parse(a[3]);
                                            var color = a[4];
                                            var soldpcs = int.Parse(a[5]);
                                            var price = int.Parse(a[6]);

                                            list.Add(new Auto(id, brand, model, year, color, soldpcs, price));
                                        }

                                        return list;
                                    }

                                }
                                ********************************************************************
                                List <Auto> autok = Auto.ReadFromCsv("autok.csv");

                                var db = autok.Count;

                                var atlagDb = autok
                                    .Select(x => x.SoldPcs)
                                    .Average();


                                void lastFive()
                                {
                                var last5 = autok
                                    .Where(x => x.Year > 2018);

                                        foreach (var item in last5)
                                        {
                                            Console.WriteLine($"- {item.Brand} {item.Model}: {item.Year.ToString()}"); 
                                        } 
                                }

                                void rankingList()
                                {
                                    var ranking = autok
                                        .OrderByDescending(x => x.SoldPcs);
                                    foreach (var item in ranking)
                                    {
                                        Console.WriteLine($"- {item.Brand}: {item.SoldPcs} darab");
                                    }   
                                }

                                // Ha egy gyĂˇrtmĂˇnyhoz tĂ¶bb model is tartozik:

                                //void rankingList()
                                //{
                                //    var ranking = autok
                                //       .GroupBy(x => x.Brand)
                                //       .OrderByDescending(g => g.Sum(x => x.SoldPcs));

                                //    foreach (var group in ranking)
                                //    {
                                //        Console.WriteLine($"- {group.Key}: {group.Sum(x => x.SoldPcs)} darab");
                                //    }
                                //}


                                Console.WriteLine($"5.feladat: {db} autĂł talĂˇlhatĂł a listĂˇban");
                                Console.WriteLine($"6. feladat: Az autĂłk esetĂ©ben az Ăˇtlagosan eladott darabszĂˇm {Math.Round(atlagDb,1)}");
                                Console.WriteLine($"7. feladat: Az elmĂşlt 5 Ă©vben gyĂˇrtott autĂłk:");
                                lastFive();
                                Console.WriteLine($"8. feladat: Legsikeresebb mĂˇrkĂˇk listĂˇja az eladott darabszĂˇm alapjĂˇn:");
                                rankingList();



                                JsonSerializerOptions option = new JsonSerializerOptions { 
                                    
                                WriteIndented = true,
                                PropertyNameCaseInsensitive = true
                                    
                                };
                                    
                                var mentes = JsonSerializer.Serialize(autok, option);
                                File.WriteAllText("export.json", mentes);
