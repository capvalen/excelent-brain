<template>
	<div>
	<div class="d-sm-flex align-items-center justify-content-between mb-4">
					<h1 class="h3 mb-0 text-gray-800">Pagos en caja</h1>
					<div class="d-flex align-items-center d-print-none">
						<select class="form-select mx-1" id="sltSede" v-model="$attrs.idSede" disabled>
							<option value="1">Sede Principal</option>
							<option value="2">Sede San Carlos</option>
						</select>
						<input type="date" class="form-control" @change="selectDate" v-model="fecha">
					</div>
	</div>
	<div class="card px-1 pt-2 ">
		<div class="m-4 d-print-none">
			<button class="btn btn-outline-success" @click="exportar()"><i class="fas fa-file-excel"></i> Exportar a Excel</button>
			<button class="btn btn-outline-primary" @click="membresias()" data-bs-target="#modalMembresias" data-bs-toggle="modal"><i class="fa-solid fa-arrow-up-right-dots"></i> Ingresar paquete</button>
			<button data-bs-toggle="modal" data-bs-target="#pagoExtras" class="btn btn-outline-secondary ms-auto"><i class="fas fa-plus"></i> Ingresos extras</button>
			<button data-bs-toggle="modal" data-bs-target="#egresosExtras" class="btn btn-outline-danger"><i class="fas fa-minus"></i> Egresos extras</button>
			<button class="btn btn-outline-secondary " v-if="consultarFecha()" @click="verTicketCierre()"> <i class="fas fa-print"></i> Ticket de cierre</button>
			<button class="btn btn-outline-secondary border-0" @click="actualizar()"> <i class="fas fa-sync"></i> Actualizar</button>
			
			
		</div>

		<div class="table-responsive">
			<table class="table table-hover mt-1 " id="table_export">
				<thead class="">
					<tr class="">
						<th class="text-primary" colspan="15"><i class="fas fa-angle-right"></i> Cuadro de entradas de dinero</th>
					</tr>
					<tr >
						<td class="text-primaryd-print-none" v-if="tienePrivilegios=='1'">@</td>
						<td class="text-primary">N°</td>
						<td class="text-primary"><i class="far fa-user"></i> | Registro</td>
						<td class="text-primary">Fact. Bol.</td>
						<td class="text-primary">Ticket</td>
						<td class="text-primary">Cliente</td>
						<td class="text-primary">Tipo</td>
						<td class="text-primary">Obs.</td>
						<td class="text-primary">Monto</td>
						<td class="text-primary">Motivo</td>
						<td class="text-primary">Medio de pago</td>
						<td class="text-primary">N° Op.</td>
						<td class="text-primary">Prof.</td>
						<td class="text-primary">Fecha y Hora</td>
						<td class="text-primary d-print-none" style="white-space: nowrap">@</td>
					</tr>
				</thead>
				<tbody>
						<tr v-for="(payment, index) in payments" >
							<td class="d-print-none" v-if="tienePrivilegios=='1'">
								<button class="btn btn-sm btn-outline-danger" @click="mostrarModalBorrar(payment.id, index)" data-bs-toggle="modal" data-bs-target="#modalMotivoBorrar" ><i class="fa-solid fa-xmark"></i></button>
							</td>
							<td>
								<span>{{index+1}}</span>
							</td>
							<td class="text-nowrap" v-if="payment.usuario" :title="payment.usuario.nombre" data-bs-toggle="tooltip" data-bs-placement="top" :data-bs-title="payment.usuario.nombre" ><i class="far fa-user"></i> {{payment.created_at | formatedDate}}</td>
							<td class="text-nowrap" v-else  :title="payment.user.nombre" data-bs-toggle="tooltip" data-bs-placement="top" :data-bs-title="payment.user.nombre"> <i class="far fa-user"></i> {{payment.created_at | formatedDate}}</td>
							<td class="comprobante-sunat">{{payment.voucher}}</td>
							<td>{{ payment.id}}</td>
							<td class="text-capitalize text-nowrap">{{ payment.customer }} <span v-if="payment.observation!=''"></span></td>
							<!-- <td v-if="payment.pay_status == 1">Sin cancelar</td>
								<td v-else-if="payment.pay_status == 2">Cancelado</td> -->
							<td>
								<span v-if="payment.continuo=='1'">N</span>
								<span v-else-if="payment.continuo=='2'">C</span>
								<span v-else-if="payment.continuo=='3'">M</span>
								<span v-else>
									<span v-if="payment.continuo=='-1'">X</span>
									<span v-if="payment.continuo==null">X</span>
								</span>
							</td>
							<td class="text-capitalize ">
								<span> {{ payment.observation }} </span>
								<span v-if="payment.descuento>0" > {{ payment.motivoDescuento }} S/ {{ parseFloat(payment.descuento).toFixed(2) }} </span>
								<span v-if="payment.rebaja>0" > {{ payment.motivoRebaja }} S/ {{ parseFloat(payment.rebaja).toFixed(2) }} </span>
							</td>
							<td class="text-nowrap" :class="{'text-danger' : payment.type==6, 'text-primary': payment.type!=6}">S/ <span v-if="payment.type==6">-</span> {{ retornarFloat(payment.price)}}</td>
							<td class="text-nowrap">
								<span v-if="payment.type==8">Adelanto de cita</span>
								<span v-if="payment.type==7">Pago de paquete</span>
								<span v-if="payment.type==5">Pago de cita</span>
								<span v-if="payment.type==4">Otros</span>
								<span v-if="payment.type==3">Informe</span>
								<span v-if="payment.type==2">Paquete Kurame</span>
								<span v-if="payment.type==1">Paquete Membresía</span>
								<span v-if="payment.type==0">Certificado</span>
								<span v-if="payment.type==15">Pago de membresía</span>
								<span v-if="payment.type==16">Revaluación gratuita</span>
								<small v-if="payment.type!=4"><br>{{ payment.detalle }}</small>
							</td>
							<td class="text-capitalize"> <span>{{queMoneda(payment.moneda)}}</span> </td>
							<td>{{ payment.voucher_issued }} </td>
							<td>{{ payment.profesional_name }}</td>
							<td>{{ fechaLatam(payment.fechaCita) }} {{ payment.horario }}</td>
							<td class="d-print-none" style="white-space: nowrap">
								<button class="btn btn-sm btn-outline-warning" v-if="esAdmin" @click="pagoSeleccionado = payment" title="Dividir pago" data-bs-toggle="modal" data-bs-target="#modalDividirPago" ><i class="fas fa-divide"></i></button>
								<button class="btn btn-outline-success btn-sm" data-bs-toggle="offcanvas" data-bs-target="#offAdjunto"  @click="verAdjunto(payment.id)" title="Adjuntar archivo"><i class="far fa-file"></i></button>
								<button class="btn btn-outline-primary btn-sm" title="Editar pago" data-bs-toggle="modal" data-bs-target="#modalEditarPago" @click="editar(index)" v-if="consultarFecha()"><i class="fa-solid fa-pen-to-square"></i></button>
								<!-- <a v-if="payment.appointment_id!==0" target="_blank" :href="`/api/pdfCupon/${payment.appointment_id}`" class="btn btn-danger btn-sm"><i class="fa-solid fa-file-pdf"></i> PDF</a> -->
								<a target="_blank" :href="`/api/pdfExtraCupon/${payment.id}`" title="Ver PDF" class="btn btn-danger btn-sm d-none"><i class="fa-solid fa-file-pdf"></i> PDF</a>
								<button class="btn btn-outline-primary btn-sm" title="Facturación Electrónica" @click="pagoSeleccionado = payment" data-bs-toggle="modal" data-bs-target="#modalFacturacion"><img :src="require('/img/sunat_logo.webp')" style="width: 15px" alt=""></button>
							</td>
						</tr>
				</tbody>
				<tfoot>
					<tr v-for="tipo in sumaTipos">
						<th colspan="7"></th>
						<th>{{ tipo.moneda }}</th>
						<th class="text-nowrap">S/ {{ tipo.suma.toFixed(2) }}</th>
						<th></th>
					</tr>
					<tr>
						<th colspan="7"></th>
						<th>Total</th>
						<th class="text-nowrap">S/ {{ parseFloat(suma).toFixed(2) }}</th>
						<th></th>
					</tr>
				</tfoot>
			</table>
		</div>
		<table class="table table-hover w-100 mt-1" id="table_export2">
			<thead class="">
				<tr class="">
					<th class="text-warning" colspan="15"><i class="fas fa-angle-right"></i> Cuadro de salidas de dinero</th>
				</tr>
				<tr>
					<td class="text-warning d-print-none" v-if="esAdmin">@</td>
					<td class="text-warning">N°</td>
					<td class="text-warning"><i class="far fa-user"></i> | Registro</td>
					<td class="text-warning">Fact. Bol.</td>
					<td class="text-warning">Ticket</td>
					<td class="text-warning">Cliente - Motivo</td>
					<td class="text-warning">Obs.</td>
					<td class="text-warning">Monto</td>
					<td class="text-warning">Motivo</td>
					<td class="text-warning">Medio de pago</td>
					<td class="text-warning">N° Op.</td>
					<td class="text-warning">Hora</td>
					<td class="text-warning d-print-none">@</td>
				</tr>
			</thead>
			<tbody>
					<tr v-for="(payment, index) in salidas">
						<td class="d-print-none" v-if="esAdmin">
							<button class="btn btn-sm btn-outline-danger" data-bs-toggle="modal" data-bs-target="#modalMotivoBorrar" ><i class="fa-solid fa-xmark"></i></button>
						</td>
						<td>
							<span>{{index+1}}</span>
						</td>
						<td v-if="payment.usuario" style="white-space: nowrap;" :title="payment.usuario.nombre" data-bs-toggle="tooltip" data-bs-placement="top" :data-bs-title="payment.usuario.nombre" ><i class="far fa-user"></i> {{payment.created_at | formatedDate}}</td>
						<td v-else style="white-space: nowrap;" title="Sin datos" data-bs-toggle="tooltip" data-bs-placement="top" data-bs-title="Sin datos">{{payment.created_at | formatedDate}}</td>
						<td>{{payment.voucher}}</td>

						<td>{{ payment.id}}</td>
						<td class="text-capitalize">{{ payment.customer }} <span v-if="payment.observation!=''"></span></td>
						<!-- <td v-if="payment.pay_status == 1">Sin cancelar</td>
							<td v-else-if="payment.pay_status == 2">Cancelado</td> -->
						<td class="text-capitalize">
							<span> {{ payment.observation }} </span>
							<span v-if="payment.descuento>0" > {{ payment.motivoDescuento }} S/ {{ parseFloat(payment.descuento).toFixed(2) }} </span>
							<span v-if="payment.rebaja>0" > {{ payment.motivoRebaja }} S/ {{ parseFloat(payment.rebaja).toFixed(2) }} </span>
						</td>
						<td :class="{'text-danger' : payment.type==6, 'text-primary': payment.type!=6}">S/ <span v-if="payment.type==6">-</span> {{ retornarFloat(payment.price)}}</td>
						<td>
							
							<span v-if="payment.type==6">Salida de dinero</span>
						</td>
						<td class="text-capitalize"> <span>{{queMoneda(payment.moneda)}}</span> </td>
						<td>{{ payment.voucher_issued }}</td>
						<td>{{ horaLatam(payment.created_at) }}</td>
						<td class="d-print-none" style="white-space: nowrap">
							<button class="btn btn-outline-success btn-sm" data-bs-toggle="offcanvas" data-bs-target="#offAdjunto"  @click="verAdjunto(payment.id)" title="Adjuntar archivo"><i class="far fa-file"></i></button>
							<button class="btn btn-outline-primary btn-sm" data-bs-toggle="modal" data-bs-target="#modalEditarPago" @click="editar(index)"><i class="fa-solid fa-pen-to-square"></i></button>
							<a v-if="payment.appointment_id!==0" target="_blank" :href="`/api/pdfCupon/${payment.appointment_id}?token=${token}`" class="btn btn-danger btn-sm"><i class="fa-solid fa-file-pdf"></i> PDF</a>
							<a target="_blank" :href="`/api/pdfExtraCupon/${payment.id}?token=${token}`" class="btn btn-danger btn-sm"><i class="fa-solid fa-file-pdf"></i> PDF</a>
						</td>
					</tr>
			</tbody>
			<tfoot>
				<tr v-for="tipo in sumaSalidas">
					<th colspan="7"></th>
					<th>{{ tipo.moneda }}</th>
					<th>S/ {{ tipo.suma.toFixed(2) }}</th>
					<th></th>
				</tr>
				<tr>
					<th colspan="7"></th>
					<th>Total</th>
					<th>S/ {{ parseFloat(sumaSal).toFixed(2) }}</th>
					<th></th>
				</tr>
			</tfoot>
		</table>
		<p class="mt-2 text-danger" v-if="eliminados.length>0"><strong>Pagos eliminados</strong></p>
		<table class="table table-hover w-100 mt-1" id="table_eliminados" v-if="eliminados.length>0">
			<thead class="">
				<tr class="">
					<th class="text-danger" colspan="15"><i class="fas fa-angle-right"></i>  Cuadro anulados</th>
				</tr>
				<tr>
					<td class="text-danger d-print-none" v-if="tienePrivilegios=='1'">@</td>
					<td class="text-danger">N°</td>
					<td class="text-danger"><i class="far fa-user"></i> | Registro</td>
					<td class="text-danger">Fact. Bol.</td>
					<td class="text-danger">Ticket</td>
					<td class="text-danger">Cliente - Motivo</td>
					<td class="text-danger">Tipo</td>
					<td class="text-danger">Obs.</td>
					<td class="text-danger">Monto</td>
					<td class="text-danger">Moneda</td>
					<td class="text-danger">Medio de pago</td>
					<td class="text-danger">N° Op.</td>
					<td class="text-danger">Hora</td>
					<td class="text-danger d-print-none">@</td>
				</tr>
			</thead>
			<tbody>
				<tr v-for="(payment, index) in eliminados">
					<td>
						<span>{{index+1}}</span>
					</td>
					<td v-if="payment.usuario" style="white-space: nowrap;" :title="payment.usuario.nombre" data-bs-toggle="tooltip" data-bs-placement="top" :data-bs-title="payment.usuario.nombre" ><i class="far fa-user"></i> {{payment.created_at | formatedDate}}</td>
					<td v-else style="white-space: nowrap;" title="Sin datos" data-bs-toggle="tooltip" data-bs-placement="top" data-bs-title="Sin datos">{{payment.created_at | formatedDate}}</td>
					<td>{{payment.voucher}}</td>

					<td>{{ payment.id}}</td>
					<td class="text-capitalize">{{ payment.customer }} <span v-if="payment.observation!='' && payment.observacion!=null"> <br />Obs. {{ payment.observation }}</span> <span class="text-danger"><br><strong>Motivo: </strong>{{payment.razon}}</span></td>
					<!-- <td v-if="payment.pay_status == 1">Sin cancelar</td>
						<td v-else-if="payment.pay_status == 2">Cancelado</td> -->
					<td>
						<span v-if="payment.continuo=='1'">N</span>
						<span v-else-if="payment.continuo=='2'">C</span>
						<span v-else-if="payment.continuo=='3'">M</span>
						<span v-else>
							<span v-if="payment.continuo=='-1'">X</span>
							<span v-if="payment.continuo==null">X</span>
						</span>
					</td>
					<td>{{ payment.observation }}</td>
					<td :class="{'text-danger' : payment.type==6, 'text-primary': payment.type!=6}">S/ <span v-if="payment.type==6">-</span> {{ retornarFloat(payment.price)}}</td>
					<td>
						<span v-if="payment.type==6">Salida de dinero</span>
						<span v-if="payment.type==5">Pago de cita</span>
						<span v-if="payment.type==3">Informe</span>
						<span v-if="payment.type==2">Paquete Kurame</span>
						<span v-if="payment.type==1">Paquete Membresía</span>
						<span v-if="payment.type==0">Certificado</span>
					</td>
					<td class="text-capitalize"> <span>{{queMoneda(payment.moneda)}}</span> </td>
					<td>{{ payment.voucher_issued }}</td>
					<td>{{ payment.profesional_name }}</td>
					<td>{{ horaLatam(payment.created_at) }}</td>
					<td class="d-print-none" style="white-space: nowrap">
							<button class="btn btn-outline-success btn-sm" data-bs-toggle="offcanvas" data-bs-target="#offAdjunto"  @click="verAdjunto(payment.id)" title="Adjuntar archivo"><i class="far fa-file"></i></button>
						<a v-if="payment.appointment_id!==0" target="_blank" :href="`/api/pdfCupon/${payment.appointment_id}?token=${token}`" class="btn btn-danger btn-sm"><i class="fa-solid fa-file-pdf"></i> PDF</a>
						<a v-else target="_blank" :href="`/api/pdfExtraCupon/${payment.id}?token=${token}`" class="btn btn-danger btn-sm"><i class="fa-solid fa-file-pdf"></i> PDF</a>
					</td>
				</tr>
			</tbody>
		</table>

	</div>

	<!-- Modal -->
	<div class="modal fade" id="modalMotivoBorrar" tabindex="-1" aria-labelledby="exampleModalLabel" aria-hidden="true">
		<div class="modal-dialog">
			<div class="modal-content">
				<div class="modal-header">
					<h1 class="modal-title fs-5" id="exampleModalLabel">Borrar pago</h1>
					<button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
				</div>
				<div class="modal-body">
					<p class="mb-0">Esta a punto de eliminar el pago:</p>
					<p class="fst-italic mb-0 text-capitalize">{{ contenido }}</p>
					<p>Ingrese una razón para borrar</p>
					<input type="text" class="form-control" v-model="razon" autocomplete="off">
				</div>
				<div class="modal-footer">
					<button type="button" class="btn btn-outline-danger" data-bs-dismiss="modal" @click="borrarPagoExtra()"><i class="fa-solid fa-trash"></i> Eliminar pago</button>
				</div>
			</div>
		</div>
	</div>
	<ModalMembresias :idUsuario="idUsuario" :vista="'buscar'"></ModalMembresias>

	<!-- Modal -->
	<div class="modal fade" id="modalEditarPago" tabindex="-1" aria-labelledby="exampleModalLabel" aria-hidden="true">
		<div class="modal-dialog modal-sm">
			<div class="modal-content">
				<div class="modal-header">
					<h1 class="modal-title fs-5" id="exampleModalLabel">Editar pago</h1>
					<button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
				</div>
				<div class="modal-body">
					<div class="form-group row">                                                    
						<div class="col-sm-12">
							<label for="">Método de pago</label>
							<select class="form-select" id="pay_status" name="pay_status" v-model="caso.moneda">
								<option v-for="moneda in monedas" :value="moneda.id">{{moneda.tipo}}</option>
							</select>
						</div>
						<div class="col-sm-12">
							<label for="">N° de Operación</label>
							<input type="text" class="form-control" v-model="caso.comprobante">
						</div>
						<div class="col-sm-12">
							<label for="">Tipo de comprobante</label>
							<select class="form-select" id="sltTipoComprobante" v-model="caso.tipo">
								<option value="1">Factura</option>
								<option value="4">Contrato</option>
								<option value="3">Boleta de venta</option>
								<option value="2">Recibo por honorarios</option>
								<option value="-1">Ninguno</option>
							</select>
						</div>
						<div class="col-sm-12" v-show="caso.tipo!=-1">
							<label for="">Boleta / Factura</label>
							<input type="text" class="form-control" v-model="caso.boleta">
						</div>
					
						<div class="form-group">
							<label for="">Observación</label>
							<textarea class="form-control" name="observation" id="observation" cols="10" rows="2" v-model="caso.observacion"></textarea>
						</div>
					</div>
				<div class="modal-footer">
					<button type="button" class="btn btn-outline-primary" data-bs-dismiss="modal" @click="editarPagoExtra()"><i class="fa-solid fa-rotate-right"></i> Actualizar pago</button>
				</div>
			</div>
			</div>
		</div>
	</div>
	
	<modal-pagos-extras :idUsuario="$attrs.idUser" :idSede="$attrs.idSede" />
	<modal-egresos-extras :idUsuario="$attrs.idUser" :nombreUser="$attrs.nombreUser" :idSede="$attrs.idSede"/>
	<OffcanvasAdjuntos :id="idSeleccionado" :foto="foto" :habilitarEliminado="habilitarEliminado" ></OffcanvasAdjuntos>
	<ModalDividirPago v-if="pagoSeleccionado" :pago="pagoSeleccionado" :idUsuario="$attrs.idUser"></ModalDividirPago>
	
		<!-- DEBUG: se envía pagoDebug en lugar de pagoSeleccionado -->
		<ModalFacturacion :idSede="$attrs.idSede" :pago="pagoSeleccionado" ></ModalFacturacion>
	
</div>
</template>

<script>
import ModalMembresias from "./ModalMembresias.vue"
import ModalPagosExtras from './../citas/ModalPagosExtras.vue'
import ModalEgresosExtras from './../citas/ModalEgresosExtras.vue'
import OffcanvasAdjuntos from './OffcanvasAdjuntos.vue'
import ModalDividirPago from "./ModalDividirPago.vue"
import ModalFacturacion from "./ModalFacturacion.vue"
import moment from 'moment'

export default{
	data(){
		return{
			payments:[], sumaTipos:[], sumaSalidas:[], salidas:[], monedas:['Efectivo', 'Depósito bancario',  'POS', 'Aplicativo Yape', 'Banco: BCP', 'Banco: BBVA', 'Banco: Interbank', 'Banco: Nación', 'Banco: Scotiabank', 'Aplicativo Plin', 'Open pay'], idSeleccionado:-1,
			idUsuario: null, tienePrivilegios: null, razon:'', queId:null, queINdex:null, contenido:'', eliminados:[], caso:{id:-1,index:-1,moneda:1, boleta:'', comprobante:'', observacion:'', tipo:-1}, foto:'', habilitarEliminado:false, fecha:moment().format('YYYY-MM-DD'), monedas:[], idSede:1, pagoSeleccionado:null,
			// DEBUG: pago de prueba para ModalFacturacion (recordar restaurar :pago="pagoSeleccionado ?? []")
			pagoDebug: {"id":49485,"patient_id":16709,"customer":"FARFAN URIBE LUCIO","categoria_egreso":null,"opcion_egreso":null,"price":"152.00","moneda":1,"type":5,"observation":null,"date":"2026-12-01","voucher":null,"voucher_issued":null,"appointment_id":67386,"created_at":"2026-12-01T18:35:05.000000Z","updated_at":"2026-12-01T18:35:05.000000Z","continuo":2,"user_id":1,"razon":"","activo":1,"rebaja":0,"motivoRebaja":null,"descuento":20,"motivoDescuento":"Convenio Corporativo: Colegio de Contadores","razonAdelanto":"","idMembresia":0,"tipo":-1,"idSede":1,"correlativo":44457,"numero_cuota":null,"paciente_certificado_id":null,"tramite_documentario_id":null,"empresa_servicio_id":null,"servicio":"Consulta inicial de Adulto","professional_id":0,"profesional_name":"Wilbert","fechaCita":"2026-12-01","sedeCitaNombre":"El Tambo","dniCliente":"45630000","tiene_adelanto":false,"horario":"09:15 am","horar":9,"detalle":"Consulta inicial de Adulto","user":{"nombre":"Recepción"},"patient":{"id":16709,"name":"FARFAN URIBE","nombres":"LUCIO","birth_date":"1998-05-02","dni":"45630000","email":"null","gender":1,"phone":"950000000","whatsapp_user":null,"occupation":"FDSFD","instruction_degree":3,"marital_status":1,"created_at":"2026-11-04T21:51:55.000000Z","updated_at":"2026-11-06T14:12:15.000000Z","discharge":null,"alta_psicologica":0,"alta_psiquiatrica":0,"faults":0,"type_dni":1,"club":0,"hobbies":"[]","activo":1,"motivo_deshabilitado":null,"etiqueta":null,"new_status":1,"seguimiento":1,"vivo":1,"recomendation":"Facebook","recomendacion_comentario":"SAFSF","sos":0,"is_interested":0,"funnel_stage":"captado","idSede":null,"empresa_id":10,"fecha_asociacion_empresa":"2026-11-06 09:12:15","assigned_user_id":null,"modality":"Presencial","converted_at":null,"alergias":null,"crm_referencia_id":null,"semaforo_activo":[]},"originalIndex":0,"isIncome":true,"displayType":"Pago Completo","displayIcon":"fa-calendar-check","displayBadgeClass":"badge-completo","iconBoxClass":"icon-completo","displayAmount":152,"patientName":"FARFAN URIBE LUCIO","serviceDetail":"Consulta inicial de Adulto","source":"payments"},
			buscarVacio:true
		}
	},
	name: 'HomePagos',
	props:{},
	components:{ ModalMembresias, ModalPagosExtras, ModalEgresosExtras, OffcanvasAdjuntos, ModalDividirPago, ModalFacturacion },
	methods:{
		verAdjunto(id){
			this.idSeleccionado=id;
			this.axios.get('/api/verAdjuntoPago/'+id)
			.then(res=> {this.foto = res.data.archivo ? res.data.archivo[0].file : '' } )
		},
			getAllExtraPayments(){
				this.habilitarEliminado=true;
				this.foto=''
				this.axios.post('/api/getAllExtraPayments',{idSede:this.$attrs.idSede})
					.then(res =>{ console.log(res.data)
						this.payments = res.data.activos
						this.salidas = res.data.salidas
						this.eliminados = res.data.eliminados
					})
				.finally(()=>{
					const tooltipTriggerList = document.querySelectorAll('[data-bs-toggle="tooltip"]')
					const tooltipList = [...tooltipTriggerList].map(tooltipTriggerEl => new bootstrap.Tooltip(tooltipTriggerEl))
				})
			},
			selectDate(e){
				this.habilitarEliminado = (e.target.value == moment().format('YYYY-MM-DD') ) ? true : false;
				this.foto=''
				this.axios.post(`/api/getExtraPaymentsByDay`,{
					'date': e.target.value,
					'idSede': this.$attrs.idSede
				})
				.then(res =>{ console.log(res.data)
					this.payments = res.data.activos
					this.salidas = res.data.salidas
					this.eliminados = res.data.eliminados
				})
			},
			exportar(){
				var table2excel = new Table2Excel();
				table2excel.export(document.getElementById('table_export'), `Caja de ${moment().format('DD-MM-YYYY hh-mm a')}`);
			},
			horaLatam(horita){
				return moment(horita).format('hh:mm a')
			},
			retornarFloat(price){
				if (price==null || price == undefined){ return '0.00'}else{
					return parseFloat(price).toFixed(2)
				}
			},
			mostrarModalBorrar(id, index){
				this.queId = id; this.queINdex = index;
				this.contenido = `${this.payments[index].customer} ${this.payments[index].observation??''}`;
			},
			borrarPagoExtra(){
				if(this.tienePrivilegios==1){
					if(this.razon==''){
						this.$swal({ icon:'error', title: 'Faltan rellenar una razón' });
					}
					else{
						this.axios.post('/api/borrarPagoExtra',{ id: this.queId, razon:this.razon})
						.then(res=> { console.log(res.data);
							this.razon='';
							if(res.data.mensaje){
								this.payments.splice(this.queIndex, 1)
								this.$swal({title: 'Elimado con éxito'})
							}
						})

					}
				}
			},
			fechaLatam(fecha) {
				if(fecha) return moment(fecha).format('DD/MM/YYYY');
			},
			editar(index){
				this.caso.index =index
				this.caso.id = this.payments[index].id
				this.caso.moneda = this.payments[index].moneda
				this.caso.boleta = this.payments[index].voucher
				this.caso.comprobante = this.payments[index].voucher_issued
				this.caso.observacion = this.payments[index].observation
			},
			editarPagoExtra(){
				this.axios.post('/api/editarPagoExtra', this.caso)
				.then(res=> {
					if(res.data.msg=='success'){
						this.$swal({title: 'Actualizado con éxito'})
						this.payments[this.caso.index].id = this.caso.id
						this.payments[this.caso.index].moneda = this.caso.moneda
						this.payments[this.caso.index].voucher = this.caso.boleta
						this.payments[this.caso.index].voucher_iss = this.caso.comprobante
						this.payments[this.caso.index].observation = this.caso.observacion
						this.payments[this.caso.index].tipo= this.caso.tipo
					}
					this.caso.tipo=-1
				})
			},
			actualizar(){ this.getAllExtraPayments() },
			consultarFecha(){
				return this.fecha == moment().format('YYYY-MM-DD')
			},

			//verTicketCierre(){ window.open('/api/ticketCierreCaja/'+this.fecha+'/'+this.$attrs.nombreUser, '_blank'); },

			verTicketCierre(){
				const fecha = this.fecha; // La fecha que ya se tiene seleccionada
				const sede = this.idSede; // La IdSede del usuario

				// Generar el enlace dinámico
				const url = `/api/ticketCierreCaja/${fecha}/${this.$attrs.nombreUser}/${sede}?token=${localStorage.getItem('token')}`;
				// Redirigir a la URL generada
				window.open(url, '_blank');
			},
			esAdmin(){
				let puede = false
				if(this.tienePrivilegios==1 || this.tienePrivilegios=='1')
					puede = true
				return puede
			},


			queMoneda(idMoneda){
				return this.monedas.find(x=> x.id == idMoneda)?.tipo
			}
	},
	mounted(){
		this.getAllExtraPayments()
		this.axios.get('/api/user')
		.then((res) => {
			this.idUsuario = res.data.user.id
			this.tienePrivilegios = res.data.user.privilegios
			this.idSede = res.data.user.idSede // Aquí obtienes la IdSede
		})
		this.axios.get("/api/listarMonedas")
		.then(resp => this.monedas = resp.data)
	},
	filters:{
		formatedDate(date){
			return moment(date).format('DD/MM/yyyy')
		}
	},
	computed:{
		suma: function (){
			this.sumaTipos=[]
			if(this.payments.length>0){
				return this.payments.reduce((suma, item)=>{ //console.log(item);
					let queIndex= this.sumaTipos.findIndex(x=> x.moneda== this.queMoneda(item.moneda) );
					if( queIndex>-1 ){ //encuentra
						if( item.type==6)
							this.sumaTipos[queIndex].suma-= parseFloat(item.price ?? 0)
						else
							this.sumaTipos[queIndex].suma+= parseFloat(item.price ?? 0)
					}else{
						if( item.type==6 )
							this.sumaTipos.push({suma: -parseFloat(item.price ?? 0), moneda: this.queMoneda(item.moneda)})
						else
							this.sumaTipos.push({suma: parseFloat(item.price ?? 0), moneda: this.queMoneda(item.moneda)})
					}
					//console.log(item.type==6);
					
					if(item.type==6){
						return suma- parseFloat(item.price??0)
					}else{
						return suma+ parseFloat(item.price??0)
					}
					
				}, 0)
			}else{
				return 0;
			}
		},
		sumaSal: function (){
			this.sumaSalidas=[]
			if(this.salidas.length>0){
				return this.salidas.reduce((suma, item)=>{
					let queIndex= this.sumaSalidas.findIndex(x=> x.moneda== this.queMoneda(item.moneda ));
					//console.log(queIndex);
					if( queIndex>-1 ){ //encuentra
						if( item.type==6)
							this.sumaSalidas[queIndex].suma-= parseFloat(item.price ?? 0)
						else
							this.sumaSalidas[queIndex].suma+= parseFloat(item.price ?? 0)
					}else{
						if( item.type==6 )
							this.sumaSalidas.push({suma: -parseFloat(item.price ?? 0), moneda: this.queMoneda(item.moneda)})
						else
							this.sumaSalidas.push({suma: parseFloat(item.price ?? 0), moneda: this.queMoneda(item.moneda)})
					}
					//console.log(item.type==6);
					
					if(item.type==6){
						return suma- parseFloat(item.price??0)
					}else{
						return suma+ parseFloat(item.price??0)
					}
					
				}, 0)
			}else{
				return 0;
			}
		}
	}
}
</script>
<style>

</style>